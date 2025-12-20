# 쿠폰 발급 MVP
- 선착순 쿠폰 발급의 시스템 초기 MVP 단계
- 완벽한 성능 최적화가 아닌, 정합성과 동시성 안전성이 보장되는 최소 구현 확보를 목표
- 이후 단계에서는 MVP를 기준으로 부하 테스트 및 모니터링 지표를 수집하고, 이를 바탕으로 점진적 개선 과정을 진행

# 선착순 쿠폰 발급 도메인 원칙
- 쿠폰 발행은 1인 1매, 중복 발급 불가
- 지정된 이벤트 시간 내에만 발급 가능
- 선착순으로 정해진 수량까지만 발급

# 데이터 모델링
- 쿠폰 발급 과정에서 두 책임을 명확히 분리하기 위해 테이블을 분리
<img alt="erd" src="https://github.com/user-attachments/assets/72cc1464-1315-440a-afbf-0df6ce1b199b" />
  
### Coupon
- 사용자에게 실제로 발급된 쿠폰 이력
- 사용자별 중복 발급 여부 판단의 기준

### CouponDetail
- 관리자가 등록한 쿠폰 정보
- 전체 수량, 남은 수량 등 쿠폰 자체의 상태 관리

# 동시성 처리 전략
### 비관락(PESSIMISTIC_WRITE) 선택 이유
- 정합성을 우선으로 생각
- 로직 이해가 명확할 것
- 장애 발생 시 원인 추적이 쉬워야함  

이에 따라:
- 쿠폰 중복 발급 여부 조회
- 쿠폰 재고 차감  

두 영역 모두에서 비관적 락을 사용  
이는 동시에 여러 사용자가 접근하더라도, DB 레벨에서 선점 락을 통해 중복 발급을 차단할 수 있는 가장 직관적인 방법이라 생각

# 코드 구조
```java
@Override
@Transactional
public IssueCouponResponse issueCoupon(IssueCouponRequest issueCouponRequest) {
    String memberId = issueCouponRequest.memberId();
    Long couponDetailId = issueCouponRequest.couponDetailId();

    // 쿠폰 발급 중복체크 (비관락)
    Long duplicateCount = couponRepository.findDuplicateIssuedCouponWithLock(couponDetailId, Long.parseLong(memberId));
    if (duplicateCount > 0) {
        throw CouponException.duplicateIssueException();
    }

    // 쿠폰 정보 조회 (비관락)
    CouponDetail couponDetail = couponDetailRepository.findByIdWithLock(couponDetailId)
            .orElseThrow(CouponException::notFoundException);

    // 발급 가능 여부 검증
    couponDetail.validatePublished();

    // 쿠폰 발급
    Coupon coupon = Coupon.issuedCoupon(memberId, couponDetail);
    Coupon savedCoupon = couponRepository.save(coupon);

    // 재고 차감
    couponDetail.decreaseRemainQuantity();

    return IssueCouponResponse.of(savedCoupon.getId(), savedCoupon.getStatus());
}
```
### 트랜잭션 설계 의도
- 중복 검증 -> 발급 -> 재고 차감을 하나의 트랜잭션으로 묶음
- 중간 실패 시 정합성 깨짐을 방지
- 모든 검증과 상태 변경은 하나의 원자적 작업으로 처리

### MVP 구조의 한계
- 쿠폰 발급 요청이 몰릴 경우
  - DB 락 대기 시간 증가
  - TPS 감소
- 모든 요청이 DB 락에 의존
- 스케일 아웃시 DB 병목이 빠르게 발생
  
다만 해당 문제를 실제로 수치로 확인하기 위해서 의도적으로 단순한 구조로 유지

# 다음
- 부하테스트를 통해 모니터링 지표를 수집
- 이를 기반으로 문제되는 부분들을 점진적으로 개선
