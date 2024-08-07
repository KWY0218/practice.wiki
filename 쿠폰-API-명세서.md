## 쿠폰 생성하기
### 기본 정보
| 메서드 | URL | 
| --- | --- |
| POST | /coupon |
### 요청
#### Body
| 이름 | 타입 | 설명 |
| --- | --- | --- |
| couponName | String | 쿠폰의 이름 |
| startDate | LocalDate | 쿠폰의 유효 기간 시작일 (형식: YYYY-MM-DD) |
| endDate | LocalDate | 쿠폰의 유효 기간 종료일 (형식: YYYY-MM-DD) |
| maxIssuePerUser | int | 1인당 발급 가능한 최대 쿠폰 수 |
| totalIssue | int | 발행 가능한 쿠폰의 총 개수 |
| discountType | String | 할인 유형 (PERCENTAGE 또는 AMOUNT) |
| discountValue | double | 할인 값 (할인율 또는 할인 금액) |
| maxDiscountAmount | double | (할인율인 경우) 최대 할인 금액 |
| discountTargets | List<String> | 할인 대상 (ALL_PRODUCTS, BRAND, CATEGORIES) |
##### 예시
```
{
    "couponName": "Summer Sale",
    "startDate": "2024-08-01",
    "endDate": "2024-08-31",
    "maxIssuePerUser": 1,
    "totalIssue": 1000,
    "discountType": "PERCENTAGE",
    "discountValue": 10,
    "maxDiscountAmount": 50,
    "discountTargets": [
        ""
    ]
}
```
### 응답
#### Body

## 쿠폰 발급 API

## 쿠폰 사용 API

## 모든 쿠폰 조회 API

## 쿠폰 수정 API