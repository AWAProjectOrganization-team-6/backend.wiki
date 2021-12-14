# Order

## GET Order

**GET** /orders/@me

**Requires login as any user type**  
Set http header `Authorization: bearer {token}`

Gets the currently logged in user's order information.
The user information is extracted using the login token.

<br>

## GET Order restaurant

**GET** /orders/restaurants/{restaurantId}

**Requires login as _ADMIN_**  
Set http header `Authorization: bearer {token}`

Gets the currently selected restaurants order information.

<br>

## POST Order

**POST** /orders

**Requires login as any user type**  
Set http header `Authorization: bearer {token}`

**Request body**  
All fields are required

| field         | type             |
| ------------- | ---------------- |
| restaurant_id | non zero integer |
| products      | array            |

```json
{
    "restaurant_id": 2,
    "products": [1, 2, 3, 4, 5, 6, 7]
}
```

<br>

## PATCH Order

**PATCH** /orders/update

**Requires login as _ADMIN_**  
Set http header `Authorization: bearer {token}`

Updates order information.

**Request body**  
All fields are required

| field      | type    |
| ---------- | ------- |
| order_id   | integer |
| status     | string  |
| ready_time | string  |

```json
{
    "orderId": 1,
    "status": "IN PROGRESS",
    "ready_time": "1/1/2021 18:30 +2"
}
```

<br>

## POST Order received

**POST** /orders/received/{orderId}

**Requires login as any user type**  
Set http header `Authorization: bearer {token}`

Sets the selected order as 'received'.

<br>

## DELETE Order

**DELETE** /orders/{orderId}

**Requires login as any user type**  
Set http header `Authorization: bearer {token}`

Deletes the order.
