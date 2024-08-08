## 쿠폰 생성하기
### 기본 정보
| 메서드 | URL | 
| --- | --- |
| POST | /coupon |
### 요청
#### Body
| 이름 | 타입 | 설명 | not null |
| --- | --- | --- | --- |
| couponName | String | 쿠폰의 이름 | O |
| startDate | LocalDate | 쿠폰의 유효 기간 시작일 (형식: YYYY-MM-DD) | O |
| endDate | LocalDate | 쿠폰의 유효 기간 종료일 (형식: YYYY-MM-DD) | O |
| maxIssuePerUserCnt| int | 1인당 발급 가능한 최대 쿠폰 수 | O |
| totalIssue | int | 발행 가능한 쿠폰의 총 개수 | O |
| discountType | String | 할인 유형 (PERCENTAGE 또는 AMOUNT) | O |
| discountValue | double | 할인 값 (할인율 또는 할인 금액) | O |
| maxDiscountAmount | double | (할인율인 경우) 최대 할인 금액 | X |
| couponType | String | 쿠폰 타입 (PRODUCT, CATEGORY, BRAND, BASKET) | O |
| targets | List | 할인 대상 (상품 id 또는 카테고리 id 또는 브랜드 id) 리스트 | X |
##### 예시
```
{
    "couponName": "Summer Sale",
    "startDate": "2024-08-01",
    "endDate": "2024-08-31",
    "maxIssuePerUserCnt": 1,
    "totalIssue": 1000,
    "discountType": "PERCENTAGE",
    "discountValue": 10,
    "maxDiscountAmount": 10000,
    "couponType": "PRODUCT",
    "targets" : [1,2,3,4]
}
```
### 응답 (성공)
#### 헤더
| 이름 | 값 |
| --- | --- |
| location | 1 |
#### 예시
```
HTTP/1.1 201 Created
Location: 1
```

## 쿠폰 발급 API
### 기본 정보
| 메서드 | URL | 
| --- | --- |
| POST | /coupon/{couponId} |
### 요청
#### 헤더
| 이름 | 값 |
| --- | --- |
| Authorization | Basic |
### 응답 (성공)
#### 헤더
| 이름 | 값 |
| --- | --- |
| location | 1 |
#### 예시
```
HTTP/1.1 201 Created
Location: 1
```
## 쿠폰 사용 API

## 모든 쿠폰 조회 API

## 쿠폰 수정 API