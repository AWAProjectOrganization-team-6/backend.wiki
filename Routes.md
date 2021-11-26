# Login

## User login

**POST** /login

Request must set http Authoriztion header to basic
and provide user account username and password.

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

Set http header `Authorizatrion: bearer {token}`.

**Request body**

All field are required.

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

Set http header `Authorizatrion: bearer {token}`.

**Request body**

All field are required.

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

## Rate restaurant

**POST** /restaurant/rate

**Requires login as _USER_**

Set http header `Authorizatrion: bearer {token}`.

**Request body**

All field are required.

```json
{
    "restaurant": 1,
    "rating": 5
}
```
