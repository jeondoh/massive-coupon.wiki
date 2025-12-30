# 개선 배경
비관락을 최소화 하고 조건부 UPDATE 적용을 통해 DB 락 경합과 트랜잭션 지연은 확실히 개선되었습니다.  
그러나 요청 수 증가에 따라 선형적으로 응답 시간이 증가하고, 쿠폰 발급 로직이 DB 트랜잭션에 종속된다는 구조적 한계는 여전히 존재했습니다.  
선착순 이벤트의 핵심 병목이였던 트랜잭션 내에 모든 로직을 데이터베이스로 처리하는 부분들을 외부로 분리할 필요가 있다고 판단하였습니다.

# Redis 도입과 트랜잭션 분리
### Redis 도입의 핵심 목적
- 불필요한 데이터베이스 반복 조회 제거
- DB 병목(X-LOCK)을 단일 Redis 연산으로 축소
- 최종 쿠폰 발급 트랜잭션 분리  

### 구조 설계
- 관리자가 이벤트 쿠폰 등록시 필요한 메타데이터를 redis hashTable 저장
- 쿠폰 중복 발급과 재고 검증은 lua 스크립트로 원자적 처리
- spring event 기반 비동기 쿠폰 발급 처리

### 코드 개선
```java
@Transactional
public void issueCoupon(IssueCouponRequest issueCouponRequest) {
    // 쿠폰 데이터 가져오기 (redis)
    CouponDetailHash couponDetailHash = couponDetailRedisRepository.findCouponDetailMetaData(...)
    // 쿠폰 일자 검증
    couponDetailHash.validateCoupon();
    ...
    // 쿠폰, 재고 검증 (lua script)
    couponLuaRepository.issuedCoupon(...);
    ...
    // 유저 쿠폰 발급 비동기 요청 (spring event)
    eventPublisher.publishEvent(...);
}
```
### 주요 변경 사항
1. 캐싱되어있는 쿠폰 데이터를 가져옵니다. 불변의 데이터(이벤트 시작 ~ 종료일, 전체 재고 수량) 항목들이 있으며, 이로 인해 빠르게 검증이 가능해집니다.
    - 매번 불필요한 데이터베이스 조회를 제거시키기 위한 의도입니다.
2. 유저 쿠폰 중복 발급 검증과 재고 검증을 lua 스크립트를 통해 원자적으로 처리합니다.
    - 기존의 재고 업데이트(X-LOCK)를 제거하고, 동시성 처리가 필요한 로직을 모아 추가적인 락 없이 처리하였습니다.
    - 검증이 끝나게 되면, 쿠폰 발급 순서를 발급받게 됩니다.
3. 이벤트 발행, 쿠폰 발급 처리
    - 검증을 끝마치면 쿠폰 발급 성공으로 반환합니다.
    - 이후 이벤트 Task당 virtual thread를 생성하여 DB에 쿠폰 발급 저장을 하게 됩니다.
    - 유저에게 빠른 응답과, 스레드 생성 비용도 낮추면서 발급까지 이루어지게 됩니다.

# Redis 도입 후 부하 테스트
### 테스트 환경
- server: 4vCPU / 8GB RAM
- Test Tool: grafana k6
- VUSER: 5,000
- Duration: 3 minutes
- Test type: Spike test
- Monitoring: Grafana (k6, mysql, spring metrics)
### 애플리케이션 설정
- HikariCP
  - pool-size: 30
  - connection-timeout: 5s
- tomcat threads
  - min-spare: 60
  - max: 100
이전 테스트 환경과 동일하나, 동시 사용자 수를 1,000 -> 5,000으로 늘렸습니다.

# 부하테스트 결과
## k6 지표
- 개선전의 시간이 지남에 따라 선형적으로 응답시간이 늘어나는 것과 달리 비교적 안정적으로 처리되고 있었습니다.
- 평균 응답시간 49.5ms, 95% 이상의 요청(P95)이 49.5ms 이내 처리됨으로써 사용자 체감 성능과 시스템 처리 효율 모두 향상되었습니다.  

![k6-dashboard](https://github.com/user-attachments/assets/b7051123-04bf-431d-b021-a7f6a8fa2430)

## Redis 지표
- Ops/sec 약 200
- connected clients 13
- 지표상으로 어떠한 병목 징후도 관찰되지 않아, 안정적으로 처리하고 있음을 확인하였습니다.  

![redis-dashboard](https://github.com/user-attachments/assets/31f0c1c9-7e9b-44a6-af66-2d0e6aeffe27)

## Spring boot 지표
### hikariCP
- 개선전의 락 대기 중인 트랜잭션이 커넥션 풀을 점유하는 현상이 사라졌으며, 지속적으로 일정하게 처리하고 있음을 확인하였습니다.  

![hikari-cp](https://github.com/user-attachments/assets/4e1da825-9026-493a-b9d8-4420c8992acd)

### 스레드 사용량
- 스레드를 최대 100개로 지정했으나, 20개 이하의 매우 작은 스레드로도 안정적으로 처리되고 있음을 확인했습니다.  

![thread](https://github.com/user-attachments/assets/a13b8c14-20b1-47e8-98b2-5c5bd6200422)

## Mysql
- Qps 133
- Row Lock Blocking 0%, Table Lock 0
- Redis 도입 이후 더이상 병목 지점을 확인할 수 없었습니다.
- 요청받는대로 쿠폰 발급(save)을 안정적으로 처리하고 있음을 확인하였습니다.

# 결론
### 지표 비교
3단계 개선 결과, `비관락 중심 -> 비관락 개선 -> Redis 도입`
- 유저수(VUser): `1000 -> 1000 -> 5000`
- 응답평균 시간: `2.02s -> 0.781s -> 0.049s`
- Row Lock Blocking: `48.7% -> 39.4% -> 0%`

### 다음으로

- Redis 도입을 통해 많은 트래픽 상황에서도 안정적인 응답 성능을 확보하였으며, DB 락 중심의 동시성 제어 구조의 한계를 해결하였습니다.
- 그러나 지금의 구조도 Redis에 강하게 의존받고 있으며, Spring Event 기반 비동기 처리가 실패했을 경우, 유실되었을 경우도 별도로 보완이 필요합니다.
- 또한 "쿠폰 발급"에 대한 도메인만 부하테스트를 진행을 한 지표이기 때문에 다른 요청들을 함께 처리하게 될 경우 완전하지 않은 지표라고 생각합니다.  

이에 제한된 리소스 서버 환경에서 더 많은 트래픽을 소화하며, 보다 안정적으로 쿠폰 발급까지 이루어 질 수 있도록 대기열 시스템을 도입하고자 합니다.
