# User

## Get all users

**GET** /users/all

**Only SUPER admin can request this.**  
**Authentication method used is basic.**

<br>

## Get user

**GET** /users/@me

**Requires login as any user type**  
Set http header `Authorization: bearer {token}`

Gets the currently logged in user's information.  
The user information is extracted using the login token.

<br>

## Create user

**POST** /users

**Request body**  
All fields are required.

| field      | type              |
| ---------- | ----------------- |
| username   | string            |
| password   | string            |
| type       | "ADMIN" or "USER" |
| first_name | string            |
| last_name  | string            |
| phone      | string            |
| email      | string            |

```json
{
    "username": "username",
    "password": "password",
    "type": "ADMIN" | "USER",
    "first_name": "name",
    "last_name": "name",
    "phone": "+358 446781020",
    "email": "user@example.com"
}
```

<br>

# Modify user

**PUT** /users/@me

**Requires login as _USER_ or _ADMIN_**  
Set http header `Authorization: bearer {token}`

**Request body**  
All fields are required.

| field      | type   |
| ---------- | ------ |
| password   | string |
| first_name | string |
| last_name  | string |
| phone      | string |
| email      | string |

```json
{
    "password": "password",
    "first_name": "name",
    "last_name": "name",
    "phone": "+358 446781020",
    "email": "user@example.com"
}
```

<br>

## Delete user

**DELETE** /users/@me

**Requires login as _USER_ or _ADMIN_**  
Set http header `Authorization: bearer {token}`

Deletes the currently logged in user's profile.

<br>

# Address

## Get user's address

**GET** /users/@me/address

**Requires login as _USER_ or _ADMIN_**  
Set http header `Authorization: bearer {token}`

Returns all of the user's addresses.

<br>

## Create address

**POST** /users/@me/address

**Requires login as _USER_ or _ADMIN_**  
Set http header `Authorization: bearer {token}`

**Request body**  
All fields are required.

| field          | type   |
| -------------- | ------ |
| street_address | string |
| city           | string |
| postcode       | string |

```json
{
    "street_address": "Haukitie 200 A 15",
    "city": "Oulu",
    "postcode": "91810"
}
```

<br>

# Delete user's address

**DELETE** /users/@me/address/{addressId}

**Requires login as _USER_ or _ADMIN_**  
Set http header `Authorization: bearer {token}`

Delete user's address that matches the given id.

<br>

# Payment information

## Get user's payment information

**GET** /users/@me/payment-info

**Requires login as _USER_**  
Set http header `Authorization: bearer {token}`

Returns all of the user's saved payment information entrys.

<br>

## Create payment information

**POST** /users/@me/payment-info

**Requires login as _USER_**  
Set http header `Authorization: bearer {token}`

**Request body**  
All fields are required if type is card else they optional.

| field           | type   | required        |
| --------------- | ------ | --------------- |
| type            | string | yes             |
| card_num        | string | if type is card |
| cvv             | string | if type is card |
| expiration_date | string | if type is card |
| first_name      | string | if type is card |
| last_name       | string | if type is card |
| street_address  | string | if type is card |
| city            | string | if type is card |
| postcode        | string | if type is card |

```json
{
    "type": "card",
    "card_num": "num",
    "cvv": "123",
    "expiration_date": "12-08-2021",
    "first_name": "Name",
    "last_name": "Name",
    "street_address": "adddress",
    "city": "city",
    "postcode": "12345"
}
```

<br>

# Delete user's payment information

**DELETE** /users/@me/payment-info/{paymentInfoId}

**Requires login as _USER_ or _ADMIN_**  
Set http header `Authorization: bearer {token}`

Delete user's payment information that matches the given id.
