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
Top most object is array.

| field         | type             | extra info                                         |
| ------------- | ---------------- | -------------------------------------------------- |
| restaurant_id | non zero integer |                                                    |
| name          | string           |                                                    |
| description   | string           |                                                    |
| price         | number           |                                                    |
| type          | string           |                                                    |
| picture       | string           | name of the image to assign after the image upload |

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

| field         | type                        |
| ------------- | --------------------------- |
| productImages | array of image file objects |
| restaurant    | non zero integer            |

<br>

## Modify products

**PATCH** /products

**Requires login as _ADMIN_**  
Set http header `Authorization: bearer {token}`

**Request body**  
All field are required.

| field      | type                    |
| ---------- | ----------------------- |
| restaurant | non zero integer        |
| products   | array of `productInfo`s |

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

| field      | type                       |
| ---------- | -------------------------- |
| restaurant | non zero integer           |
| products   | array of product entry ids |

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

| field       | type                   |
| ----------- | ---------------------- |
| product_id  | non zero integer       |
| percent_off | number between 1 and 0 |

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

| field       | type                   |
| ----------- | ---------------------- |
| product_id  | non zero integer       |
| percent_off | number between 1 and 0 |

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
