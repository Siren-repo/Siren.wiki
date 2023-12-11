## Request/Response
- Request
    - HTTP method + URL path
    - With authorization in header : Bearer {accessToken}
    - body : JSON
        
        ```jsx
        {
        	key: value
        }
        ```
        
- Response
    - Status code
    - body : JSON
        - 성공
        
        ```jsx
        {
        	"status" : "CREATED/OK",
        	"message" : "",
        	"data" : {
        		key : value
        	}
        }
        ```
        
        - 실패
        
        ```jsx
        {
        	"status" : "",
        	"message" : "",
        	"data" : null
        }
        ```
        

## 공통

- 회원가입 : `POST` /api/users
- 로그인 : `POST` /api/users/sessions
- 로그아웃 : `PATCH` /api/users/sessions
- 토큰 재발행: `PATCH` /api/users/sessions/renew
- 아이템 조회: `GET` /api/items/{itemId}
- 카테고리에 해당하는 아이템 목록 조회: `GET` /api/items?categoryType=xxx&categoryName=xxx
- 아이템 영양정보 조회: `GET` /api/items/{itemId}/nutrition
- 카테고리 타입 별 목록 조회: `GET` /api/categories?categoryType=xxx
- 단일 매장 조회: `GET` /api/stores/details/{storeId}
- 전체 매장 목록 조회: `GET` /api/stores/all
- 내 주변 매장 조회: `GET` /api/stores/nearby?latitude=xxx&longitude=xxx&radiusKm=xxx

## 주문

- 주문 등록 : `POST` /api/orders
- 주문 상태 변경: `PUT` /api/orders/{orderId}/status
    - Accessible only to STAFF or ADMIN
- 주문 취소: `PUT` /api/orders/{orderId}/cancel
    - Accessible only to STAFF or ADMIN

## 카테고리
- 카테고리 등록: `POST` /api/categories
    - Accessible only to ADMIN

## 아이템

- 아이템 등록: `POST` /api/items
    - Accessible only to STAFF or ADMIN
- 아이템 수정: `PUT` /api/items/{itemId}
    - Accessible only to STAFF or ADMIN
- 아이템 삭제: `DELETE` /api/items/{itemId}
    - Accessible only to STAFF or ADMIN

## 재고

- 재고 등록: `POST` /api/stocks
    - Accessible only to STAFF or ADMIN
- 매장별 모든 재고 조회: `GET` /api/stocks/{storeId}
    - Accessible only to STAFF or ADMIN
- 매장별 특정 아이템 재고 조회: `GET` /api/stocks/{storeId}/{itemId}
    - Accessible only to STAFF or ADMIN
- 재고 수정: `PUT` /api/stocks/{storeId}/{itemId}
    - Accessible only to STAFF or ADMIN
- 재고 삭제: `DELETE` /api/stocks/{storeId}/{itemId}
    - Accessible only to STAFF or ADMIN

## 매장

- 매장 등록: `POST` /api/stores/register
    - Accessible only to ADMIN
- 매장 수정: `PUT` /api/stores/update/{storeId}
    - Accessible only to ADMIN
- 매장 수정: `PUT` /api/stores/delete/{storeId}
    - Accessible only to ADMIN