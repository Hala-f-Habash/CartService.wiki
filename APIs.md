# 🛒 Cart Module

**Entities:** `Cart` · `CartItem`  

> One customer can have **many carts** (1-many). Cart operations use `cartId` directly — customer context is only needed for creating a cart and listing all carts. Cart, items, and cart payment are **hard deleted** after a successful order is created. `CartPayment` is a cart sub-resource.

<details open>
<summary><strong>🧺 Cart</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers/{id}/cart` | List all carts for a customer |
| ![POST](https://img.shields.io/badge/POST-green) | `/carts` | Create a new cart for a customer |
| ![GET](https://img.shields.io/badge/GET-blue) | `/carts/{cartId}` | Get cart by ID |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/carts/{cartId}` | Hard delete cart (cascades to items and payment) |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/carts/{cartId}/status` | Update status |


---

### GET `/customers/{id}/cart`

**Response `200 OK`**
```json
{
  "customerId": 1,
  "data": [
    {
      "id": 1,
      "customerId": 1,
      "creationDate": "2024-06-01T08:00:00Z",
      "lastUpdateDate": "2024-06-01T09:30:00Z",
      "totalAmount": 87.50
    },
    {
      "id": 2,
      "customerId": 1,
      "creationDate": "2024-05-15T10:00:00Z",
      "lastUpdateDate": "2024-05-15T10:00:00Z",
      "totalAmount": 0.00
    }
  ]
}
```

**Response `404 Not Found`**
```json
{
  "error": "No active cart found for this customer",
  "customerId": 1
}
```

---

### POST `/carts`

**Response `201 Created`**

**Request Body**
```json
{
  "customerId": 1
}
```

```json
{
  "id": 2,
  "customerId": 1,
  "creationDate": "2024-06-01T11:00:00Z",
  "lastUpdateDate": "2024-06-01T11:00:00Z",
  "totalAmount": 0.00,
  "items": []
}
```

**Response `409 Conflict`**
```json
{
  "error": "An active cart already exists for this customer",
  "cartId": 1
}
```

---

### GET `/carts/{cartId}`

**Response `200 OK`**
```json
{
  "id": 1,
  "customerId": 1,
  "creationDate": "2024-06-01T08:00:00Z",
  "lastUpdateDate": "2024-06-01T09:30:00Z",
  "totalAmount": 87.50,
  "items": [
    {
      "id": 1,
      "productId": 5,
      "productName": "Milk",
      "quantity": 3,
      "unitPrice": 12.50,
      "totalPrice": 37.50
    }
  ]
}
```

**Response `404 Not Found`**
```json
{
  "error": "Cart not found",
  "cartId": 1
}
```

---


### DELETE `/carts/{cartId}`

> Hard deletes the cart along with all its items and its payment record. Called by the Orchestrator after successful order creation.

**Response `200 OK`**
```json
{
  "customerId": 1,
  "message": "Cart and associated data deleted successfully"
}
```

### PATCH `/carts/{cartId}/status`

> Updates the status of a cart (e.g., for marking as abandoned, processing, or completed before deletion).

**Request Body**
```json
{
  "status": "active"
}
```

**Response `200 OK`**


**Response `400 Bad Request`**
```json
{
  "error": "Invalid status value",
  "available": ["active", "abandoned", "processing", "completed"],
  "requested": "invalid_status",
  "cartId": 1,
  "customerId": 1
}
```
</details>


<details>

<summary><strong>🧾 Cart Items</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/carts/{cartId}/items` | List cart items |
| ![GET](https://img.shields.io/badge/GET-blue) | `/carts/{cartId}/items/{itemId}` | Get specific cart item |
| ![POST](https://img.shields.io/badge/POST-green) | `/carts/{cartId}/items` | Add item to cart |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/carts/{cartId}/items/{itemId}/quantity` | Update quantity |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/carts/{cartId}/items/{itemId}` | Remove item |

---

### GET `/carts/{cartId}/items`

**Response `200 OK`**
```json
{
  "cartId": 1,
  "customerId": 1,
  "data": [
    {
      "id": 1,
      "productId": 5,
      "productName": "Milk",
      "quantity": 3,
      "unitPrice": 12.50,
      "totalPrice": 37.50
    },
    {
      "id": 2,
      "productId": 8,
      "productName": "Cheese",
      "quantity": 2,
      "unitPrice": 25.00,
      "totalPrice": 50.00
    }
  ],
  "cartTotalAmount": 87.50
}
```

---

### GET `/carts/{cartId}/items/{itemId}`

**Response `200 OK`**
```json
{
  "id": 1,
  "cartId": 1,
  "productId": 5,
  "productName": "Milk",
  "quantity": 3,
  "unitPrice": 12.50,
  "totalPrice": 37.50
}
```

---

### POST `/carts/{cartId}/items`

**Request Body**
```json
{
  "productId": 5,
  "quantity": 2
}
```

**Response `201 Created`**
```json
{
  "id": 3,
  "cartId": 1,
  "productId": 5,
  "productName": "Milk",
  "quantity": 2,
  "unitPrice": 12.50,
  "totalPrice": 25.00
}
```

**Response `400 Bad Request`**
```json
{
  "error": "Insufficient stock",
  "available": 1,
  "requested": 2
}
```

---

### PATCH `/carts/{cartId}/items/{itemId}/quantity`

**Request Body**
```json
{
  "quantity": 5
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "productId": 5,
  "productName": "Milk",
  "quantity": 5,
  "unitPrice": 12.50,
  "totalPrice": 62.50
}
```

---

### DELETE `/carts/{cartId}/items/{itemId}`

**Response `200 OK`**
```json
{
  "id": 1,
  "message": "Item removed from cart successfully"
}
```

</details>

---

