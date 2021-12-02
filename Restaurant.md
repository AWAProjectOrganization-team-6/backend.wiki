# Restaurant

## Get all restaurants

**GET** /restaurant

<br>

## Get single restaurant

**GET** /restaurant/{restaurantId}

<br>

## Get restaurants menu

**GET** /restaurant/{restaurantId}/menu

<br>

## Create restaurant

**POST** /restaurant

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.

**Request body**

All fields are required.

| field       | type                    | required |
| ----------- | ----------------------- | -------- |
| name        | string                  | yes      |
| address     | string                  | yes      |
| price_level | integer between 1 and 4 | yes      |
| type        | string                  | yes      |
| picture     | string                  | yes      |

```json
{
    "name": "restaurant name",
    "address": "restaurant address",
    "price_level": 4,
    "type": "restaurant type",
    "picture": "image.jpg"
}
```

<br>

## Modify restaurant

**PUT** /restaurant

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.

**Request body**

All fields are required.

| field      | type                    | required |
| ---------- | ----------------------- | -------- |
| restaurant | non zero integer        | yes      |
| info       | `restaurantInfo` object | yes      |

**`restaurantInfo` Object**

All fields are required.

| field       | type                    | required |
| ----------- | ----------------------- | -------- |
| name        | string                  | yes      |
| address     | string                  | yes      |
| price_level | integer between 1 and 4 | yes      |
| type        | string                  | yes      |
| picture     | string                  | yes      |

```json
{
    "restaurant": 4,
    "info": {
        "name": "restaurant name",
        "address": "restaurant address",
        "price_level": 4,
        "type": "restaurant type",
        "picture": "image.jpg"
    }
}
```

<br>

## Delete restaurant

**DELETE** /restaurant/{restaurantId}

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.

<br>

## Upload restaurant image

**POST** /restaurant/upload

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.

**Request body**

Set http header `Content-type: multipart/form-data`

All fields are required

| field      | type             |
| ---------- | ---------------- |
| restaurant | non zero integer |
| image      | file             |

<br>

# Operating hours

## Get operating hours

**GET** /restaurant/{restaurantId}/operating-hours

<br>

## Create operating hours

**POST** /restaurant/operating-hours

**Requires login as _ADMIN_**  
Set http header `Authorization: bearer {token}`.

**Request body**  
All fields are required.  
Top most object is array

| field                | type                         | required |
| -------------------- | ---------------------------- | -------- |
| restaurant_id        | non zero integer             | yes      |
| opening_time         | time string                  | yes      |
| closing_time         | time string                  | yes      |
| kitchen_closing_time | integer (should be positive) | yes      |
| days                 | comma list of week days      | yes      |

```json
[
    {
        "restaurant_id": 2,
        "opening_time": "12:30 +2",
        "closing_time": "22:00 +2",
        "kitchen_closing_time": 30,
        "days": "mon, tue, wed"
    }
]
```

<br>

## Modify operating hours

**PATCH** /restaurant/operating-hours

**Requires login as _ADMIN_**  
Set http header `Authorization: bearer {token}`.

**Request body**  
All fields are required.

| field           | type                          | required |
| --------------- | ----------------------------- | -------- |
| restaurant      | non zero integer              | yes      |
| operating_hours | array of `operatingHoursInfo` | yes      |

**`operatingHoursInfo` object**  
Not all fields are requred.

| field               | type                         | required |
| ------------------- | ---------------------------- | -------- |
| operating_hours_id  | non zero integer             | yes      |
| opening_time        | time string                  | no       |
| closing_time        | time string                  | no       |
| kitchen_closng_time | integer (should be positive) | no       |
| days                | comma list of week days      | no       |

```json
{
    "restaurant": 2,
    "operating_hours": [
        {
            "operating_hours_id": 2,
            "opening_time": "12:30 +2",
            "closing_time": "22:00 +2",
            "kitchen_closing_time": 30,
            "days": "mon, tue, wed"
        }
    ]
}
```

<br>

## Delete operating hours

**PATCH** /restaurant/operating-hours/delete

**Requires login as _ADMIN_**  
Set http header `Authorization: bearer {token}`.

**Request body**  
All fields are required.

| field           | type                               | required |
| --------------- | ---------------------------------- | -------- |
| restauran       | non zero integer                   | yes      |
| operating_hours | array of operating hours entry ids | yes      |

```json
{
    "restaurant": 2,
    "operating_hours": [1, 2, 3, 4]
}
```

<br>

# Rating

## Rate restaurant

**POST** /restaurant/rate

**Requires login as _USER_**

Set http header `Authorization: bearer {token}`.

**Request body**

All fields are required.

| field     | type                    | required |
| --------- | ----------------------- | -------- |
| restauran | non zero integer        | yes      |
| rating    | integer between 1 and 5 | yes      |

```json
{
    "restaurant": 1,
    "rating": 5
}
```
