# PRODJET Coding Assignment
## Backend Intern

## Project Title
**Coupon Code Engine API**

---

# Assignment

## Problem Statement

Build a backend service for applying coupon codes during checkout.

The system should allow:

- Creating coupons
- Listing all coupons
- Applying a coupon to a cart amount
- Disabling a coupon

---

## Coupon Example

```json
{
  "id": 1,
  "code": "SAVE100",
  "discountType": "FLAT",
  "discountValue": 100,
  "minCartValue": 500,
  "isActive": true
}
```

---

## Required Features

The backend should support:

1. Creating coupons
2. Listing all coupons
3. Applying a coupon to a cart amount
4. Disabling a coupon

---

## Required APIs

### 1. Create Coupon

```http
POST /coupons
```

Request body:

```json
{
  "code": "SAVE100",
  "discountType": "FLAT",
  "discountValue": 100,
  "minCartValue": 500
}
```

Expected response:

```json
{
  "message": "Coupon created successfully",
  "coupon": {
    "id": 1,
    "code": "SAVE100",
    "discountType": "FLAT",
    "discountValue": 100,
    "minCartValue": 500,
    "isActive": true
  }
}
```

---

### 2. List All Coupons

```http
GET /coupons
```

Expected response:

```json
[
  {
    "id": 1,
    "code": "SAVE100",
    "discountType": "FLAT",
    "discountValue": 100,
    "minCartValue": 500,
    "isActive": true
  }
]
```

---

### 3. Apply Coupon

```http
POST /coupons/apply
```

Request body:

```json
{
  "code": "SAVE100",
  "cartValue": 800
}
```

Expected response:

```json
{
  "cartValue": 800,
  "discount": 100,
  "finalAmount": 700,
  "message": "Coupon applied successfully"
}
```

---

### 4. Disable Coupon

```http
PATCH /coupons/:code/disable
```

Example:

```http
PATCH /coupons/SAVE100/disable
```

Expected response:

```json
{
  "message": "Coupon disabled successfully"
}
```

---

## Business Rules

Your backend must follow these rules:

1. Coupon code should be unique.
2. Coupon should be active to be applied.
3. Cart value should be greater than or equal to the minimum cart value.
4. Final amount should never go below 0.
5. Support at least two discount types:
   - `FLAT`
   - `PERCENTAGE`

### FLAT Discount

Example:

```txt
₹100 off
```

### PERCENTAGE Discount

Example:

```txt
10% off
```

---

## Example Test Cases

### Case 1: Valid Flat Coupon

Coupon:

```txt
Code: SAVE100
Type: FLAT
Discount: ₹100
Minimum Cart Value: ₹500
```

Cart value:

```txt
₹800
```

Expected result:

```txt
Discount: ₹100
Final Amount: ₹700
```

---

### Case 2: Cart Value Less Than Minimum Required Value

Coupon:

```txt
Code: SAVE100
Minimum Cart Value: ₹500
```

Cart value:

```txt
₹300
```

Expected result:

```txt
Error: Cart value should be at least ₹500
```

---

### Case 3: Percentage Coupon

Coupon:

```txt
Code: WELCOME10
Type: PERCENTAGE
Discount: 10%
Minimum Cart Value: ₹300
```

Cart value:

```txt
₹1000
```

Expected result:

```txt
Discount: ₹100
Final Amount: ₹900
```

---

## Bonus Features

Attempt bonus features only after completing the required APIs.

- Expiry date for coupon
- Maximum discount limit for percentage coupon
- Proper request validation
- Centralized error handling
- Unit tests
- TypeScript
- Database instead of in-memory array
- Postman collection
- Clean layered structure:
  - routes
  - controllers
  - services
  - repositories

---

## Expected Output

A working backend API where:

- Coupons can be created
- Coupons can be listed
- Coupon can be applied to cart value
- Coupon can be disabled
- Proper errors are returned for invalid cases

---

## Final Note

Please focus on building a working and clean solution first.

Complete the required APIs first, then move to bonus features.

We are more interested in how you think, structure your code, handle business rules, and explain your solution.
