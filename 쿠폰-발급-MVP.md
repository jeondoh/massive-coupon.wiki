# 선착순 쿠폰 발급 도메인 원칙
- 쿠폰 발행은 1인 1매, 중복 발급 불가
- 지정된 시간 내에 이벤트에 참여하여 지정된 수량만큼 선착순으로 발급

# 데이터 모델링
- 쿠폰 발행 기능을 구현하기 위해 Coupon 테이블과 CouponDetail 테이블을 나눔
<img alt="erd" src="https://github.com/user-attachments/assets/72cc1464-1315-440a-afbf-0df6ce1b199b" />
  
### Coupon
- 유저 쿠폰 발급 테이블
- CouponDetail 테이블과 ManyToOne 관계

### CouponDetail
- 쿠폰 정보 테이블
- 관리자가 등록한 쿠폰 정보 관리
- 전체 수량 및 남은 수량을 반정규화

# 코드 구조
```java
@Override
@Transactional
public IssueCouponResponse issueCoupon(IssueCouponRequest issueCouponRequest) {
    String memberId = issueCouponRequest.memberId();
    Long couponDetailId = issueCouponRequest.couponDetailId();

    // 쿠폰 발급 중복체크
    Long duplicateCount = couponRepository.findDuplicateIssuedCouponWithLock(couponDetailId, Long.parseLong(memberId));
    if (duplicateCount > 0) {
        throw CouponException.duplicateIssueException();
    }

    CouponDetail couponDetail = couponDetailRepository.findByIdWithLock(couponDetailId)
            .orElseThrow(CouponException::notFoundException);

    // 발행일자 이전에 발급 요청시 예외
    couponDetail.validatePublished();

    // 쿠폰 발급
    Coupon coupon = Coupon.issuedCoupon(memberId, couponDetail);
    Coupon savedCoupon = couponRepository.save(coupon);

    // 쿠폰 재고 차감
    couponDetail.decreaseRemainQuantity();

    return IssueCouponResponse.of(savedCoupon.getId(), savedCoupon.getStatus());
}
```
- 쿠폰 Validation 부터 쿠폰 발급 및 수량 차감까지 하나의 트랜잭션 내에서 처리
- ..WithLock()으로 정의된 메서드는 동시성 제어를 위한 PESSIMISTIC_WRITE, 비관락 적용


### 이후 단계별로 개선하는 과정들을 작성하겠습니다.
