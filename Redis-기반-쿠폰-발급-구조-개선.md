# 개선 배경
비관락 최소화를 통해 DB 락 경합과 트랜잭션 지연은 일정 부분 개선되었으나, 다음과 같은 구조적 한계는 여전히 존재하였습니다.
- 요청 수 증가에 따라 응답 시간이 선형적으로 증가
- 로직 전체가 DB 트랜잭션에 종속
- DB 커넥션 점유 시간이 길어지며, 확장성에 명확한 한계  

선착순 이벤트의 특성상 모든 요청이 동일 쿠폰 Row에 경쟁적으로 접근하는 구조 자체를 변경하지 않으면 근본적인 해결이 어렵다고 판단하였습니다.  
이에 따라 동시성 제어와 검증 로직을 DB 외부로 분리하고, 쿠폰 발급(저장) 역할만 수행하도록 구조를 재설계하였습니다.

# Redis 도입의 목적
- DB 기반 동시성 제어 제거
- 쿠폰 검증 로직을 단일 Redis 연산으로 축소
- DB 트랜잭션 범위 최소화
- 사용자에게 빠른 응답 반환
즉 검증은 Redis, 영속화는 DB로 책임을 분리하여 병목을 해소하고자 했습니다.

# 구조 설계
### 데이터 흐름
1. 쿠폰 메타데이터 캐싱
    - 이벤트 시작 시, 쿠폰 메타데이터를 Redis Hash에 저장
2. 동시성 검증 (Lua Script)
    - 중복 발급 여부
    - 재고 처리
    - 발급 순서 부여
3. 비동기 발급 처리
    - 검증 성공 시 즉시 응답
    - 실제 DB 저장은 spring event + virtual thread로 비동기 처리

### 코드 구조
```java
@Transactional
public void issueCoupon(IssueCouponRequest issueCouponRequest) {
    // Redis 캐시 데이터 조회
    CouponDetailHash couponDetailHash = couponDetailRedisRepository.findCouponDetailMetaData(...)
    // 쿠폰 기간 검증
    couponDetailHash.validateCoupon();
    ...
    // 중복 발급 + 재고 검증 (lua script)
    couponLuaRepository.issuedCoupon(...);
    ...
    // 쿠폰 발급 이벤트 발행
    eventPublisher.publishEvent(...);
}
```
### 주요 변경 사항
|구분|개선 전|개선 후|
|------|---|---|
|중복/재고 검증|DB 비관락, 유니크 제약 조건|Redis Lua 원자 연산|
|트랜잭션 범위|검증 + 저장|저장|
|응답 시점|트랜잭션 종료 후|검증 직후|
|동시성 제어|DB 비관락|Redis 단일 연산|

# Redis 도입 후 부하 테스트
### 테스트 환경
- server: 4vCPU / 8GB RAM
- Test Tool: grafana k6
- VUSER: 2,000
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
> 이전 테스트 환경과 동일하나, 동시 사용자 수를 1,000 -> 2,000으로 늘렸습니다.

# 부하테스트 결과
## k6 지표
- 평균 응답 시간: 약 49ms
- P95: 50ms 이하
- Redis 도입 이전과 달리, 시간 경과에 따른 응답 시간 증가 현상이 완전히 제거되었습니다.

![k6-dashboard](https://github.com/user-attachments/assets/b7051123-04bf-431d-b021-a7f6a8fa2430)

## Redis 지표
- Ops/sec: 약 200
- connected clients: 13
- Redis 자체에서도 병목 징후 없이 안정적으로 처리됨을 확인하였습니다.

![redis-dashboard](https://github.com/user-attachments/assets/31f0c1c9-7e9b-44a6-af66-2d0e6aeffe27)

## Spring boot 지표
### hikariCP
- Pending 상태 없음
- Active 커넥션 수 안정적 유지

![hikari-cp](https://github.com/user-attachments/assets/4e1da825-9026-493a-b9d8-4420c8992acd)

### 스레드 사용량
- 최대 스레드 100 설정, 실제 사용은 20개 이하
- 트랜잭션 분리로 인해 커넥션 점유 시간과 스레드 사용량 모두 감소하였습니다.

![thread](https://github.com/user-attachments/assets/a13b8c14-20b1-47e8-98b2-5c5bd6200422)

## Mysql 지표
- Qps: 133
- Row Lock Blocking: 0%
- Table Lock: 0
- Redis 도입 이후 더이상 병목 지점을 확인할 수 없었습니다.
- 순수 쿠폰 발급인 저장 역할만 수행하였습니다.

# 지표 비교 요약
|항목|비관락 구조|락 개선|Redis 도입|
|------|---|---|---|
|VUser|1,000|1,000|2,000|
|평균 응답 시간|2.02s|0.78s|0.049s|
|최대 응답 시간|4.69s|2.41s|0.053s|
|Row Lock|48.7%|39.4%|0%| 

# 결론 및 한계
Redis 도입을 통해 DB 락 중심의 병목 구조를 제거하고, 많은 동시 요청에서도 안정적인 응답 성능을 확보하였습니다.  
또한 트랜잭션 범위 최소화 및 분리로 커넥션 점유 시간, 응답속도를 개선시켰습니다.  
다만, 현재 구조는 다음과 같은 한계로 인해 보완이 필요합니다.
1. Redis 의존성
    - Redis 장애 시 전체 발급 로직 영향
    - 고가용성 필요
2. Spring Event 기반 비동기 처리
    - 이벤트 유실 가능성 존재
    - 재시도 및 보상 로직 필요
3. 도메인 한정 테스트
    - 쿠폰 발급 API 단일 기준
    - 실서비스 환경인 다중 API 혼합 트래픽일 경우 추가 검증이 필요

### 다음으로
한계를 보완하기 위해 다음과 같이 개선을 진행하려 합니다.
- 책임에 따라 서버 분리, 멀티모듈화
- 메시지 큐 기반 비동기 처리
- 대기열 기반 트래픽 제어

최종 목표는 제한된 리소스 환경에서도 예측 가능한 성능을 제공하는 구조입니다.  
[대기열 기반 쿠폰 발급 아키텍처 적용](https://github.com/jeondoh/massive-coupon/wiki/%EB%8C%80%EA%B8%B0%EC%97%B4-%EA%B8%B0%EB%B0%98-%EC%BF%A0%ED%8F%B0-%EB%B0%9C%EA%B8%89-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%A0%81%EC%9A%A9)

