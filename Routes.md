# Restaurant

## Get all restaurants

**GET** /restaurant

## Get single restaurant

**GET** /restaurant/{restaurantId}

## Get restaurants menu

**GET** /restaurant/{restaurantId}/menu

## Create restaurant

**POST** /restaurant

**Requires login as _ADMIN_**

Set http header `Authorizatrion: bearer {token}`

<span style="font-size:1.2rem">Request body</span>

All field are required

```json
{
    "name": "restaurant name",
    "address": "restaurant address",
    "price_level": 4,
    "type": "restaurant type",
    "picture": "image.jpg"
}
```

## Modify restaurant

**PUT** /restaurant

**Requires login as _ADMIN_**

Set http header `Authorizatrion: bearer {token}`

<span style="font-size:1.2rem">Request body</span>

All field are required

```json
{
    "name": "restaurant name",
    "address": "restaurant address",
    "price_level": 4,
    "type": "restaurant type",
    "picture": "image.jpg"
}
```

## Rate restaurant

**POST** /restaurant/rate

**Requires login as _USER_**
Set http header `Authorizatrion: bearer {token}`

<span style="font-size:1.2rem">Request body</span>

All field are required

```json
{
    "restaurant": 1,
    "rating": 5
}
```
