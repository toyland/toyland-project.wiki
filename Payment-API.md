# 📌 Payment API 문서

## 1. 📝 결제 단 건 조회
**GET** `/api/v1/payments/{paymentId}`  
결제 단 건을 조회하는 API입니다.

### 🔹 요청 파라미터
| Name      | Type  | Location | Description |
|-----------|------|----------|-------------|
| paymentId | UUID | path     | 결제 ID |

### 🔹 응답 예시
#### ✅ 200 성공
```json
{
  "httpSuccessCode": "USER_SIGNUP",
  "result": {
    "paymentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "orderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "paymentStatus": "PRE_PAYMENT"
  }
}
```
### ❌ 400 잘못된 요청
```json
{
  "code": "INVALID_REQUEST",
  "message": "잘못된 요청입니다."
}
```

---

## 2. 📝 결제 수정
**PUT** `/api/v1/payments/{paymentId}`  
결제를 수정하는 API입니다.

### 🔹 요청 본문
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "paymentStatus": "PRE_PAYMENT",
  "orderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

### 🔹 응답 예시
#### ✅ 200 성공
```json
{
  "httpSuccessCode": "USER_SIGNUP",
  "result": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "paymentStatus": "PRE_PAYMENT",
    "orderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```
### ❌ 400 잘못된 요청
```json
{
  "code": "INVALID_REQUEST",
  "message": "잘못된 요청입니다."
}
```

---

## 3. 🗑️ 결제 삭제
**DELETE** `/api/v1/payments/{paymentId}`  
결제를 삭제하는 API입니다.

### 🔹 요청 파라미터
| Name      | Type  | Location | Description |
|-----------|------|----------|-------------|
| paymentId | UUID | path     | 결제 ID |

### 🔹 응답 예시
#### ✅ 204 성공  
결제 삭제 성공 시 응답 본문 없음

### ❌ 400 잘못된 요청
```json
{
  "code": "INVALID_REQUEST",
  "message": "잘못된 요청입니다."
}
```
### ❌ 401 인증되지 않은 요청
```json
{
  "code": "UNAUTHORIZED",
  "message": "인증되지 않은 요청입니다."
}
```

---

## 4. 🛒 결제 생성
**POST** `/api/v1/payments`  
결제를 생성하는 API입니다.

### 🔹 요청 본문
```json
{
  "orderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "totalPrice": 0
}
```

### 🔹 응답 예시
#### ✅ 201 성공
```json
{
  "httpSuccessCode": "USER_SIGNUP",
  "result": {
    "paymentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "orderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "paymentStatus": "PRE_PAYMENT"
  }
}
```
### ❌ 400 잘못된 요청
```json
{
  "code": "INVALID_REQUEST",
  "message": "잘못된 요청입니다."
}
```

---

## 5. 🔍 결제 검색
**GET** `/api/v1/payments/search`  
결제 데이터를 검색하는 API입니다.  
예시:  
`http://localhost:8080/api/v1/payments/search?paymentStatus=PRE_PAYMENT&size=5&sort=createdAt,asc`  
`http://localhost:8080/api/v1/payments/search?paymentId=0a792c67-1ef6-4421-847f-fd6ea22ca90b&size=5&sort=createdAt,asc`

### 🔹 요청 파라미터
| Name            | Type   | Location | Description |
|----------------|--------|----------|-------------|
| paymentId      | UUID   | query    | 결제 ID |
| paymentStatus  | String | query    | 결제 상태 |
| page           | Int    | query    | 페이지 번호 |
| size           | Int    | query    | 페이지 크기 |
| sort           | String | query    | 정렬 기준 |

### 🔹 응답 예시
#### ✅ 200 성공
```json
{
  "httpSuccessCode": "USER_SIGNUP",
  "result": {
    "totalPages": 1,
    "totalElements": 5,
    "size": 5,
    "content": [
      {
        "paymentId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "paymentStatus": "PRE_PAYMENT",
        "orderId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "createdAt": "2025-02-25T05:10:05.218Z"
      }
    ],
    "number": 0,
    "first": true,
    "last": true,
    "empty": false
  }
}
```
### ❌ 400 잘못된 요청
```json
{
  "code": "INVALID_REQUEST",
  "message": "잘못된 요청입니다."
}
```




