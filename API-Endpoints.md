# API Endpoints
## API 개수
```java
  - AddressController.java
    ├── GET APIs: 2
    ├── POST APIs: 1
    ├── PUT APIs: 1
    └── DELETE APIs: 1
  - QnaController.java
    ├── POST APIs: 1
    ├── PUT APIs: 1
    └── DELETE APIs: 1
  - OrderController.java
    ├── GET APIs: 2
    ├── POST APIs: 1
    ├── PUT APIs: 3
    └── DELETE APIs: 1
  - PaymentController.java
    ├── GET APIs: 2
    ├── POST APIs: 1
    ├── PUT APIs: 1
    └── DELETE APIs: 1
  - ProductController.java
    ├── GET APIs: 2
    ├── POST APIs: 1
    ├── PUT APIs: 1
    └── DELETE APIs: 1
  - RegionController.java
    ├── GET APIs: 2
    ├── POST APIs: 1
    ├── PUT APIs: 1
    └── DELETE APIs: 1
  - ReviewController.java
    ├── GET APIs: 2
    ├── POST APIs: 1
    ├── PUT APIs: 1
    └── DELETE APIs: 1
  - StoreController.java
    ├── GET APIs: 2
    ├── POST APIs: 2
    ├── PUT APIs: 1
    └── DELETE APIs: 1
  - UserController.java
    ├── GET APIs: 2
    ├── POST APIs: 1
    ├── PUT APIs: 1
    └── DELETE APIs: 1
==========================
API Statistics
==========================
─ GET APIs: 20
─ POST APIs: 11
─ PUT APIs: 12
─ DELETE APIs: 10
─ Total APIs: 53
==========================

```

## 💳 결제 (Payment API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/v1/payments/{paymentId} | 결제 단 건 조회 |
| PUT    | /api/v1/payments/{paymentId} | 결제 수정 |
| DELETE | /api/v1/payments/{paymentId} | 결제 삭제 |
| POST   | /api/v1/payments | 결제 생성 |
| GET    | /api/v1/payments/search | 결제 검색 |

## 🌍 지역 (Region API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/v1/regions/{regionId} | 지역 단 건 조회 |
| PUT    | /api/v1/regions/{regionId} | 지역 수정 |
| DELETE | /api/v1/regions/{regionId} | 지역 삭제 |
| POST   | /api/v1/regions | 지역 등록 |
| GET    | /api/v1/regions/search | 지역 검색 |

## 🛒 주문 (Order API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| PUT    | /api/v1/orders/{orderId}/status | 주문 수정 (주문 처리) |
| PUT    | /api/v1/orders/{orderId}/menu | 주문 수정 (주문 사항 변경) |
| PUT    | /api/v1/orders/{orderId}/cancel | 주문 취소 |
| POST   | /api/v1/orders | 주문 생성 |
| GET    | /api/v1/orders/{orderId} | 주문 단 건 조회 |
| DELETE | /api/v1/orders/{orderId} | 주문 삭제 |
| GET    | /api/v1/orders/search | 주문 검색 |

## 🛍️ 상품 (Product API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/v1/products/{productId} | 상품 단 건 조회 |
| PUT    | /api/v1/products/{productId} | 상품 수정 |
| DELETE | /api/v1/products/{productId} | 상품 삭제 |
| POST   | /api/v1/products | 상품 등록 |
| GET    | /api/v1/products/search | 상품 검색 |

## ⭐ 리뷰 (Review API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/v1/reviews/{reviewId} | review 조회 |
| PUT    | /api/v1/reviews/{reviewId} | review 수정 |
| DELETE | /api/v1/reviews/{reviewId} | review 삭제 |
| POST   | /api/v1/reviews | review 등록 |
| GET    | /api/v1/reviews/search | review 검색 |

## 👤 사용자 (User API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| PUT    | /api/v1/users | 회원 수정 |
| POST   | /api/v1/users/signup | 회원 가입 |
| GET    | /api/v1/users/{userId} | 회원 단 건 조회 |
| DELETE | /api/v1/users/{userId} | 회원 삭제 |
| GET    | /api/v1/users/search | 회원 검색 |

## 🏷️ 카테고리 (Category API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/v1/categories/{categoryId} | 카테고리 단 건 조회 |
| PUT    | /api/v1/categories/{categoryId} | 카테고리 수정 |
| DELETE | /api/v1/categories/{categoryId} | 카테고리 삭제 |
| POST   | /api/v1/categories | 카테고리 등록 |
| GET    | /api/v1/categories/search | 카테고리 검색 |

## 🏪 음식점 (Store API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/v1/stores/{storeId} | 상점 단 건 조회 |
| PUT    | /api/v1/stores/{storeId} | 상점 수정 |
| DELETE | /api/v1/stores/{storeId} | 상점 삭제 |
| POST   | /api/v1/stores | 상점 등록 |
| POST   | /api/v1/stores/{storeId}/categories | 상점의 카테고리 설정 |
| GET    | /api/v1/stores/search | 상점 검색 |

## 📬 주소 (Address API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/v1/addresses/{addressId} | 주소 단 건 조회 |
| PUT    | /api/v1/addresses/{addressId} | 주소 수정 |
| DELETE | /api/v1/addresses/{addressId} | 주소 삭제 |
| POST   | /api/v1/addresses | 주소 등록 |
| GET    | /api/v1/addresses/search | 주소 검색 |

## ❓ QnA (QnA API)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/v1/qna/{qnaId} | QnA 조회 |
| PUT    | /api/v1/qna/{qnaId} | QnA 수정 |
| DELETE | /api/v1/qna/{qnaId} | QnA 삭제 |
| POST   | /api/v1/qna | QnA 등록 |
| GET    | /api/v1/qna/search | QnA 검색 |
