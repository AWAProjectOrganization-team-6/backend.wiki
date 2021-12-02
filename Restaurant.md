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

| field       | type                    |
| ----------- | ----------------------- |
| name        | string                  |
| address     | string                  |
| price_level | integer between 1 and 4 |
| type        | string                  |
| picture     | string                  |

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

## Upload restaurant image

**POST** /restaurant/upload

**Requires login as _ADMIN_**  
Set http header `Authorization: bearer {token}`.

**Request body**  
Set http header `Content-type: multipart/form-data`  
All fields are required

| field      | type             |
| ---------- | ---------------- |
| image      | file             |
| restaurant | non zero integer |

<br>
## Modify restaurant

**PUT** /restaurant

**Requires login as _ADMIN_**  
Set http header `Authorization: bearer {token}`.

**Request body**  
All fields are required.

| field      | type                    |
| ---------- | ----------------------- |
| restaurant | non zero integer        |
| info       | `restaurantInfo` object |

**`restaurantInfo` Object**  
All fields are required.

| field       | type                    |
| ----------- | ----------------------- |
| name        | string                  |
| address     | string                  |
| price_level | integer between 1 and 4 |
| type        | string                  |
| picture     | string                  |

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

| field                | type                         |
| -------------------- | ---------------------------- |
| restaurant_id        | non zero integer             |
| opening_time         | time string                  |
| closing_time         | time string                  |
| kitchen_closing_time | integer (should be positive) |
| days                 | comma list of week days      |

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

| field           | type                          |
| --------------- | ----------------------------- |
| restaurant      | non zero integer              |
| operating_hours | array of `operatingHoursInfo` |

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

| field           | type                               |
| --------------- | ---------------------------------- |
| restauran       | non zero integer                   |
| operating_hours | array of operating hours entry ids |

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

| field     | type                    |
| --------- | ----------------------- |
| restauran | non zero integer        |
| rating    | integer between 1 and 5 |

```json
{
    "restaurant": 1,
    "rating": 5
}
```
