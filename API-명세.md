> [!Note]
> 로컬 테스트를 쉽게 진행하기 위해 `docker-compose.yml`을 작성하였습니다.
> 저는 intellij의 http request 기능을 사용하기 위해 `db-mysql`, `db-redis`만 컨테이너로 실행시켰는데, (post-man 같은) 외부의 툴을 사용하시는 분은 **gradle로 jar파일을 빌드하신 뒤** `services` 전체를 컨테이너로 실행해주세요.


# 로그인 : `POST` /login
### Required
#### Body
`username` = [string]
`password` = [string]

### Request
```http
POST http://localhost:8080/login
Content-Type: application/json

{
  "username": "donghar",
  "password": "donghar_password"
}
```

### Response
```http
HTTP/1.1 200 
Content-Type: application/json

{
  "message": "success",
  "data": null
}
```


# 로그아웃 : `POST` /logout
### Request
```http
POST http://localhost:8080/logout
Cookie: JSESSIONID=B69BE873502B5C3866DAB68E8D978208
```

### Response
```http
HTTP/1.1 200 
Content-Type: application/json

{
  "message": "success",
  "data": null
}
```


# 상품 조회 : `GET` /products
### Required
#### Param
`pageNumber` = [integer]
`pageSize` = [integer]

### Optional
#### Param
`sellerId` = [long]
`status` = [string (`PREPARING`, `ON_SALE`, `RESERVED`, `SOLD` 중 1)]
#### Cookie
`JSESSIONID`=[string]

### Request
```http
GET http://localhost:8080/products?pageNumber=4&pageSize=5
```

### Response
```http
HTTP/1.1 200 
Content-Type: application/json

{
  "message": "success",
  "data": {
    "content": [
      {
        "id": 16,
        "name": "abc",
        "price": 1000,
        "status": "SOLD",
        "version": 1
      },
      {
        "id": 17,
        "name": "abc",
        "price": 1000,
        "status": "SOLD",
        "version": 1
      },
      {
        "id": 18,
        "name": "abc",
        "price": 1000,
        "status": "SOLD",
        "version": 1
      },
      {
        "id": 19,
        "name": "something",
        "price": 10000,
        "status": "ON_SALE",
        "version": 1
      }
    ],
    "pageInfo": {
      "pageNumber": 4,
      "pageSize": 5,
      "totalPages": 4,
      "totalElements": 19,
      "isFirst": false,
      "isLast": true
    }
  }
}
```


# 내가 판매 중인 상품 조회 : `GET` /products/my
### Required
#### Cookie
`JSESSIONID`=[string]
#### Param
`pageNumber` = [integer]
`pageSize` = [integer]

### Optional
#### Param
`hasOrder` = [boolean]
`status` = [string (`PREPARING`, `ON_SALE`, `RESERVED`, `SOLD` 중 1)]

### Request
```http
GET http://localhost:8080/products/my?pageNumber=1&pageSize=5
Cookie: JSESSIONID=B69BE873502B5C3866DAB68E8D978208
```

### Response
```http
HTTP/1.1 200 
Content-Type: application/json

{
  "message": "success",
  "data": {
    "content": [
      {
        "id": 20,
        "name": "something",
        "price": 10000,
        "status": "ON_SALE",
        "version": 1,
        "orders": []
      },
      {
        "id": 21,
        "name": "something",
        "price": 10000,
        "status": "ON_SALE",
        "version": 1,
        "orders": []
      }
    ],
    "pageInfo": {
      "pageNumber": 1,
      "pageSize": 5,
      "totalPages": 1,
      "totalElements": 2,
      "isFirst": true,
      "isLast": true
    }
  }
}
```


# 상품 상세조회 : `GET` /products/{id}
### Required
(None)

### Optional
#### Cookie
`JSESSIONID` = [string]

### Request
```http
GET http://localhost:8080/products/18
```

### Response
```http
HTTP/1.1 200 
Content-Type: application/json

{
  "message": "success",
  "data": {
    "id": 18,
    "name": "abc",
    "price": 1000,
    "status": "SOLD",
    "version": 1,
    "orders": []
  }
}
```


# 상품 등록 : `POST` /products
### Required
#### Cookie
`JSESSIONID` = [string]
#### Body
`name` = [string]
`price` = [integer]
`quantity` = [integer]

### Request
```http
POST http://localhost:8080/products
Content-Type: application/json
Cookie: JSESSIONID=B69BE873502B5C3866DAB68E8D978208

{
  "name": "something",
  "price": 10000,
  "quantity": 2
}
```

### Response
```http
HTTP/1.1 201 
Location: /products/21
Content-Type: application/json

{
  "message": "success",
  "data": null
}
```


# 상품 주문 : `POST` /products/{id}/orders
### Required
#### Cookie
`JSESSIONID` = [string]
#### Body
`version` = [integer]

### Request
```http
POST http://localhost:8080/products/4/orders
Content-Type: application/json
Cookie: JSESSIONID=B69BE873502B5C3866DAB68E8D978208

{
  "version": 1
}
```

### Response
```http
HTTP/1.1 201 
Location: /orders/1
Content-Type: application/json

{
  "message": "success",
  "data": null
}
```


# 내 주문 조회 : `GET` /orders/my
### Required
#### Cookie
`JSESSIONID` = [string]
#### Param
`pageNumber` = [integer]
`pageSize` = [integer]

### Optional
#### Param
`status` = [string (`REQUESTED`, `CONFIRMED`, `FINISHED` 중 1)

### Request
```http
GET http://localhost:8080/orders/my?pageNumber=1&pageSize=5
Cookie: JSESSIONID=C18CC0B3602E6A913993C20279773B25
```

### Response
```http
HTTP/1.1 200 
Content-Type: application/json

{
  "message": "success",
  "data": {
    "content": [
      {
        "id": 1,
        "buyerId": 2,
        "buyerName": "donghar2",
        "productId": 4,
        "productName": "abc",
        "price": 1000,
        "status": "REQUESTED"
      }
    ],
    "pageInfo": {
      "pageNumber": 1,
      "pageSize": 5,
      "totalPages": 1,
      "totalElements": 1,
      "isFirst": true,
      "isLast": true
    }
  }
}
```


# 판매 승인 : `POST` /orders/{id}/confirm
### Required
#### Cookie
`JSESSIONID` = [string]

### Requset
```http
POST http://localhost:8080/orders/2/confirm
Cookie: JSESSIONID=C18CC0B3602E6A913993C20279773B25
content-length: 0
```

### Response
```http
HTTP/1.1 200 
Content-Type: application/json

{
  "message": "success",
  "data": null
}
```

# 구매 확정 : `POST` /orders/{id}/finish
### Required
#### Cookie
`JSESSIONID` = [string]

### Request
```http
POST http://localhost:8080/orders/2/finish
Cookie: JSESSIONID=C18CC0B3602E6A913993C20279773B25
```

### Response
```http
HTTP/1.1 200 
Content-Type: application/json

{
  "message": "success",
  "data": null
}
```