# Product

## Get products

**GET** /products

<br>

## Create products

**POST** /products

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.

**Request body**

All field are required.

Top most object is array

| field         | type             | extra info                                        | required |
| ------------- | ---------------- | ------------------------------------------------- | -------- |
| restaurant_id | non zero integer |                                                   | yes      |
| name          | string           |                                                   | yes      |
| description   | string           |                                                   | yes      |
| price         | number           |                                                   | yes      |
| type          | string           |                                                   | yes      |
| picture       | string           | name of the image to asing after the image upload | yes      |

```json
[
    {
        "restaurant_id": 2,
        "name": "product name",
        "description": "product description",
        "price": 12.35,
        "type": "product category",
        "picture": "product image"
    }
]
```

<br>

## Upload product images

**POST** /products/upload

**Requires login as _ADDMIN_**

Set http header `Authorization: bearer {token}`

**Request body**

Set http header `Content-type: multipart/form-data`

All fields are required.

| field         | type                        | required |
| ------------- | --------------------------- | -------- |
| productImages | array of image file objects | yes      |
| restaurant    | non zero integer            | yes      |

<br>

## Modify products

**PATCH** /products

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.

**Request body**

All field are required.

| field      | type                    | required |
| ---------- | ----------------------- | -------- |
| restaurant | non zero integer        | yes      |
| products   | array of `productInfo`s | yes      |

**`productInfo` object**

All fields are not required.

| field       | type             | required |
| ----------- | ---------------- | -------- |
| product_id  | non zero integer | yes      |
| name        | string           | no       |
| description | string           | no       |
| price       | number           | no       |
| type        | string           | no       |
| picture     | string           | no       |

```json
{
    "restaurant": 1,
    "products": [
        {
            "product_id": 1,
            "name": "product name",
            "description": "product description",
            "price": 12.35,
            "type": "product category",
            "picture": "product image"
        }
    ]
}
```

<br>

## Delete products

**PATCH** /products

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.

**Request body**

All field are required.

| field      | type                       | required |
| ---------- | -------------------------- | -------- |
| restaurant | non zero integer           | yes      |
| products   | array of product entry ids | yes      |

```json
{
    "restaurant": 1,
    "products": [1, 2, 3, 4]
}
```

<br>

# Special offer

## Get special offers

**GET** /products/special-offers

<br>

## Create special offer

**POST** /products/special-offers

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.

**Request body**

All field are required.

| field       | type                   | required |
| ----------- | ---------------------- | -------- |
| product_id  | non zero integer       | yes      |
| percent_off | number between 1 and 0 | yes      |

```json
{
    "product_id": 1,
    "percent_off": 0.5
}
```

<br>

## Modify special offer

**PUT** /products/special-offers/{specialOfferId}

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.

**Request body**

All field are required.

| field       | type                   | required |
| ----------- | ---------------------- | -------- |
| product_id  | non zero integer       | yes      |
| percent_off | number between 1 and 0 | yes      |

```json
{
    "product_id": 1,
    "percent_off": 0.5
}
```

<br>

## Modify special offer

**DELETE** /products/special-offers/{specialOfferId}

**Requires login as _ADMIN_**

Set http header `Authorization: bearer {token}`.
