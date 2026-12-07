# Khedmah Loyalty — SDK API Documentation

**Audience:** Khedmah integration / development team
**Version:** 1.0
**Last updated:** 20 May 2026

---

## 1. Overview

This document describes the REST APIs the Khedmah team uses to integrate with the Loyalty
platform. It covers the customer lifecycle for the loyalty programme:

- **Register** a customer into the programme
- Read a customer's **profile and point balance** ("Me")
- **Earn** points on a transaction
- **Redeem** points against a purchase
- **Cancel** a previous redemption
- Read a customer's **transaction history**

All APIs are standard **REST over HTTPS**. Requests and responses use **JSON**. The backend is
built on Node.js / Express.

---

## 2. General Information

| Item | Value |
|------|-------|
| Base URL | `{{BASE_URL}}` *(staging / production value provided separately by the loyalty team)* |
| Endpoint prefix | `{{BASE_URL}}/api/v1/khedmah-sdk` |
| HTTP method | All 6 endpoints use **`POST`** |
| Request content type | `Content-Type: application/json` |
| Response content type | `application/json` |
| Character encoding | UTF-8 |

> All endpoint paths in this document are relative to the **endpoint prefix** above.
> Example: endpoint `/register` → full URL `{{BASE_URL}}/api/v1/khedmah-sdk/register`.

---

## 3. Authentication

Every request **must** include a static API key in the request header.

| Header | Required | Description |
|--------|----------|-------------|
| `api-key` | Yes | The API key. Alias header `x-api-key` is also accepted. |

The API key value (`{{API_KEY}}`) is shared securely with the Khedmah team and is **not**
included in this document.

**Authentication failures:**

| Condition | HTTP status | Message |
|-----------|-------------|---------|
| No `api-key` / `x-api-key` header sent | `401` | `No API key provided. Use header 'api-key' or 'x-api-key'.` |
| API key value is incorrect | `401` | `Invalid API key. Expected: xxxxxxxx...` |

---

## 4. Standard Response Format

All endpoints return a consistent JSON envelope:

```json
{
  "status": 200,
  "message": "Human-readable description",
  "data": { },
  "total_count": null
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | number | Mirrors the HTTP status code (`200`, `400`, `401`, `404`, `500`). |
| `message` | string | Human-readable result / error description. |
| `data` | object \| array \| null | The response payload. `null` on most errors. |
| `total_count` | number \| null | Total record count for paginated responses; `null` otherwise. |

### Exception — Validation errors

When request body validation fails (e.g. a required field is missing or a type is wrong), the
response uses a **different shape** and HTTP status `400`:

```json
{
  "success": false,
  "message": "Validation error",
  "errors": [
    { "field": "customer_id", "message": "\"customer_id\" is required" }
  ]
}
```

Always check for **both** shapes when handling `400` responses.

---

## 5. Endpoint Reference

### 5.1 Register Customer

Enrols a customer into the loyalty programme. **Idempotent** — if the `customer_id` already
exists, the customer is not duplicated; their `name` / `email` / `mobile` are updated if changed,
and the existing tier is returned.

| | |
|---|---|
| **Method & Path** | `POST /api/v1/khedmah-sdk/register` |
| **Headers** | `api-key`, `Content-Type: application/json` |

**Request body**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `customer_id` | string | Yes | Max 50 chars. Unique customer identifier from Khedmah. |
| `name` | string | No | Max 100 chars. |
| `email` | string | No | Valid email format, max 100 chars. |
| `mobile` | string | No | Max 20 chars. |
| `requested_by` | string | No | Max 100 chars. Must match a configured **App Type** name on the server. |

**Example request**

```json
{
  "customer_id": "KHEDMAH-100245",
  "name": "Ahmed Al Balushi",
  "email": "ahmed@example.com",
  "mobile": "+96891234567",
  "requested_by": "Khedmah App"
}
```

**Success response — `200`** (new customer)

```json
{
  "status": 200,
  "message": "Customer registered successfully",
  "data": {
    "customer_tier": { "en": "Bronze", "ar": "برونزي" }
  },
  "total_count": null
}
```

**Success response — `200`** (customer already exists)

```json
{
  "status": 200,
  "message": "Customer already registered",
  "data": {
    "customer_tier": { "en": "Silver", "ar": "فضي" }
  },
  "total_count": null
}
```

**Error cases**

| HTTP | Message | Cause |
|------|---------|-------|
| `400` | `customer_id is required` | `customer_id` missing. |
| `400` | `App type not found` | `requested_by` does not match any configured App Type. |
| `400` | `Validation error` | Field type/format validation failed (see §4). |
| `401` | Auth message | Missing/invalid API key. |
| `500` | `Internal server error` | Unexpected server error. |

**curl**

```bash
curl -X POST "{{BASE_URL}}/api/v1/khedmah-sdk/register" \
  -H "api-key: {{API_KEY}}" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "KHEDMAH-100245",
    "name": "Ahmed Al Balushi",
    "email": "ahmed@example.com",
    "mobile": "+96891234567",
    "requested_by": "Khedmah App"
  }'
```

---

### 5.2 View Customer ("Me")

Returns a customer's profile, current point balance, tier, and progress toward the next tier.

| | |
|---|---|
| **Method & Path** | `POST /api/v1/khedmah-sdk/customer` |
| **Headers** | `api-key`, `Content-Type: application/json` |

**Request body**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `customer_id` | string | Yes | Max 50 chars. |

**Example request**

```json
{
  "customer_id": "KHEDMAH-100245"
}
```

**Success response — `200`**

```json
{
  "status": 200,
  "message": "Point balance retrieved successfully",
  "data": {
    "name": "Ahmed Al Balushi",
    "email": "ahmed@example.com",
    "mobile": "+96891234567",
    "point_balance": 1250,
    "customer_tier": { "en": "Silver", "ar": "فضي" },
    "next_tier": {
      "required_point": "0",
      "en": "Gold",
      "ar": "ذهبي",
      "next_tier_progress": { },
      "eligibility_status": { }
    }
  },
  "total_count": null
}
```

> `next_tier` is `null` when the customer is already at the highest tier.
> `next_tier_progress` and `eligibility_status` are included only when tier progress data is
> available; their internal structure is determined by the loyalty platform.

**Error cases**

| HTTP | Message | Cause |
|------|---------|-------|
| `400` | `customer_id is required` | `customer_id` missing. |
| `404` | `Customer not found` | No customer with the given `customer_id`. |
| `401` | Auth message | Missing/invalid API key. |
| `500` | `Internal server error` | Unexpected server error. |

**curl**

```bash
curl -X POST "{{BASE_URL}}/api/v1/khedmah-sdk/customer" \
  -H "api-key: {{API_KEY}}" \
  -H "Content-Type: application/json" \
  -d '{ "customer_id": "KHEDMAH-100245" }'
```

---

### 5.3 Earn Points (Add Points)

Awards loyalty points for a customer transaction. Points are calculated server-side from the
configured **point criteria**, the **payment method**, and the customer's **tier multiplier**.

| | |
|---|---|
| **Method & Path** | `POST /api/v1/khedmah-sdk/add-points` |
| **Headers** | `api-key`, `Content-Type: application/json` |

**Request body**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `customer_id` | string | Yes | Max 50 chars. |
| `transaction_id` | string | Yes | Max 100 chars. **Must be unique** — used for idempotency. |
| `transaction_value` | number | Yes | Positive, up to 2 decimal places. Total transaction amount. |
| `payment_method` | string | No | Must be a payment method configured for the supplied criteria. |
| `metadata` | object | No | Contains the line items — see below. |
| `metadata.items` | array | No | List of items the points are calculated from. |
| `metadata.items[].criteria_code` | string | Yes (per item) | Max 50 chars. Must match a configured point criteria. |
| `metadata.items[].price` | number | Yes (per item) | Positive, up to 2 decimal places. |
| `metadata.items[].account_no` | string | No | Max 50 chars. |
| `requested_by` | string | No | Max 100 chars. App Type name. |

**Example request**

```json
{
  "customer_id": "KHEDMAH-100245",
  "transaction_id": "TXN-2026-0500123",
  "transaction_value": 45.500,
  "payment_method": "CARD",
  "requested_by": "Khedmah App",
  "metadata": {
    "items": [
      { "criteria_code": "FUEL", "price": 30.000, "account_no": "ACC-7781" },
      { "criteria_code": "STORE", "price": 15.500 }
    ]
  }
}
```

**Success response — `200`**

```json
{
  "status": 200,
  "message": "Loyalty points processed successfully",
  "data": {
    "points_awarded": 320,
    "point_balance": 1570
  },
  "total_count": null
}
```

When one or more criteria are skipped because a usage limit was reached, the response also
includes a `skipped_criteria` array and a `note`:

```json
{
  "status": 200,
  "message": "Loyalty points processed successfully",
  "data": {
    "points_awarded": 200,
    "point_balance": 1450,
    "skipped_criteria": [
      {
        "criteria_code": "FUEL",
        "reason": "Usage limit reached",
        "current_count": 5,
        "limit": 5
      }
    ],
    "note": "1 criteria skipped due to usage limits"
  },
  "total_count": null
}
```

> **Point calculation note:** For percentage-based criteria, the awarded points are computed as
> `price × pointRate × 1000 ÷ 100` (the ×1000 factor is applied per Khedmah's requirement), then
> multiplied by the customer's tier multiplier and rounded up. Flat-rate criteria award a fixed
> number of points. Expect point values to be scaled accordingly.

**Error cases**

| HTTP | Message | Cause |
|------|---------|-------|
| `400` | `customer_id, transaction_value, and transaction_id are required` | A required field is missing. |
| `400` | `Transaction already processed` | A transaction with this `transaction_id` already exists. |
| `400` | `Missing criteria codes: <codes>` | One or more `criteria_code` values are not configured. |
| `400` | `Payment method '<x>' not supported for criteria: <details>` | The `payment_method` is not configured for a supplied criteria. |
| `400` | `Validation error` | Field type/format validation failed (see §4). |
| `404` | `Customer not found` | No customer with the given `customer_id`. |
| `401` | Auth message | Missing/invalid API key. |
| `500` | `Internal server error` / `Error processing items` | Unexpected server error. |

**curl**

```bash
curl -X POST "{{BASE_URL}}/api/v1/khedmah-sdk/add-points" \
  -H "api-key: {{API_KEY}}" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "KHEDMAH-100245",
    "transaction_id": "TXN-2026-0500123",
    "transaction_value": 45.50,
    "payment_method": "CARD",
    "requested_by": "Khedmah App",
    "metadata": {
      "items": [
        { "criteria_code": "FUEL", "price": 30.00 },
        { "criteria_code": "STORE", "price": 15.50 }
      ]
    }
  }'
```

---

### 5.4 Redeem Points

Redeems loyalty points against a purchase. Points are consumed on a **FIFO** basis (oldest
points first). The conversion is **1 point = 1 currency unit** — `total_spent` is the number of
points to redeem.

| | |
|---|---|
| **Method & Path** | `POST /api/v1/khedmah-sdk/redeem-points` |
| **Headers** | `api-key`, `Content-Type: application/json` |

**Request body**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `customer_id` | string | Yes | Max 50 chars. |
| `transaction_id` | string | Yes | Max 100 chars. **Must be unique.** Keep this — it is needed to cancel the redemption later. |
| `total_spent` | number | Yes | Positive, up to 2 decimal places. Number of points to redeem. |
| `requested_by` | string | No | Max 100 chars. Must resolve to a configured App Type. |

**Example request**

```json
{
  "customer_id": "KHEDMAH-100245",
  "transaction_id": "RDM-2026-0500987",
  "total_spent": 500,
  "requested_by": "Khedmah App"
}
```

**Success response — `200`**

```json
{
  "status": 200,
  "message": "Points redeemed successfully",
  "data": {
    "total_spent": 500,
    "point_balance": 1070,
    "used_loyalty_points": [
      {
        "loyalty_point_id": "665f1a2b3c4d5e6f7a8b9c0d",
        "original_points": 300,
        "points_used": 300,
        "fully_redeemed": true,
        "expiryDate": "2026-12-31T00:00:00.000Z",
        "earnedAt": "2025-12-15T09:30:00.000Z"
      },
      {
        "loyalty_point_id": "665f1a2b3c4d5e6f7a8b9c1e",
        "original_points": 400,
        "points_used": 200,
        "fully_redeemed": false,
        "expiryDate": "2027-01-31T00:00:00.000Z",
        "earnedAt": "2026-01-20T11:00:00.000Z"
      }
    ]
  },
  "total_count": null
}
```

**Error cases**

| HTTP | Message | Cause |
|------|---------|-------|
| `400` | `customer_id, total_spent, and transaction_id are required` | A required field is missing. |
| `400` | `Transaction already processed` | A transaction with this `transaction_id` already exists. |
| `400` | `Insufficient points. Available: <x>, Requested: <y>` | Customer balance is lower than `total_spent`. |
| `400` | `Validation error` | Field type/format validation failed (see §4). |
| `404` | `Customer not found` | No customer with the given `customer_id`. |
| `404` | `App type requested by not found` | `requested_by` does not match a configured App Type. |
| `401` | Auth message | Missing/invalid API key. |
| `500` | `Internal server error` | Unexpected server error. |

**curl**

```bash
curl -X POST "{{BASE_URL}}/api/v1/khedmah-sdk/redeem-points" \
  -H "api-key: {{API_KEY}}" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "KHEDMAH-100245",
    "transaction_id": "RDM-2026-0500987",
    "total_spent": 500,
    "requested_by": "Khedmah App"
  }'
```

---

### 5.5 Cancel Redemption

Reverses a previous redemption and restores the redeemed points to the customer.

| | |
|---|---|
| **Method & Path** | `POST /api/v1/khedmah-sdk/cancel-redeem-points` |
| **Headers** | `api-key`, `Content-Type: application/json` |

**Request body**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `customer_id` | string | Yes | Max 50 chars. Must match the customer of the original redemption. |
| `transaction_id` | string | Yes | Max 100 chars. The `transaction_id` of the **original redemption** (from §5.4). |

**Example request**

```json
{
  "customer_id": "KHEDMAH-100245",
  "transaction_id": "RDM-2026-0500987"
}
```

**Success response — `200`**

```json
{
  "status": 200,
  "message": "Points processed successfully",
  "data": {
    "points_added": 500,
    "point_balance": 1570
  },
  "total_count": null
}
```

**Error cases**

| HTTP | Message | Cause |
|------|---------|-------|
| `400` | `customer_id and transaction_id are required` | A required field is missing. |
| `400` | `Customer ID does not match transaction` | `customer_id` is not the customer of the original redemption. |
| `400` | `Transaction already cancelled` | This redemption has already been cancelled. |
| `400` | `Validation error` | Field type/format validation failed (see §4). |
| `404` | `Redemption transaction not found` | No redemption transaction with the given `transaction_id`. |
| `401` | Auth message | Missing/invalid API key. |
| `500` | `Internal server error` | Unexpected server error. |

**curl**

```bash
curl -X POST "{{BASE_URL}}/api/v1/khedmah-sdk/cancel-redeem-points" \
  -H "api-key: {{API_KEY}}" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "KHEDMAH-100245",
    "transaction_id": "RDM-2026-0500987"
  }'
```

---

### 5.6 Transaction History

Returns a customer's loyalty transaction history (last **12 months**), paginated.

| | |
|---|---|
| **Method & Path** | `POST /api/v1/khedmah-sdk/transaction-history` |
| **Headers** | `api-key`, `Content-Type: application/json` |

**Request body**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `customer_id` | string | Yes | Max 50 chars. |
| `page` | number | No | Integer ≥ 1. Default `1`. |
| `limit` | number | No | Integer ≥ 1. Default `20`. |

**Example request**

```json
{
  "customer_id": "KHEDMAH-100245",
  "page": 1,
  "limit": 20
}
```

**Success response — `200`**

```json
{
  "status": 200,
  "message": "Transaction history retrieved successfully",
  "data": {
    "customer": {
      "name": "Ahmed Al Balushi",
      "email": "ahmed@example.com",
      "mobile": "+96891234567",
      "point_balance": 1570,
      "customer_tier": { "en": "Silver", "ar": "فضي" }
    },
    "transactions": [
      {
        "id": "665f1a2b3c4d5e6f7a8b9c0d",
        "type": "earn",
        "title": "Points Earned",
        "description": "Points earned via Khedmah SDK - Khedmah App",
        "points": 320,
        "date": "12/05/26 14:05",
        "transaction_id": "TXN-2026-0500123",
        "status": "completed",
        "metadata": { }
      },
      {
        "id": "665f1a2b3c4d5e6f7a8b9c1e",
        "type": "redeem",
        "title": "Points Redeemed",
        "description": "Points redeemed for purchase",
        "points": 500,
        "date": "10/05/26 09:42",
        "transaction_id": "RDM-2026-0500987",
        "status": "completed",
        "metadata": { }
      }
    ],
    "pagination": {
      "current_page": 1,
      "total_pages": 3,
      "total_count": 47,
      "per_page": 20,
      "has_next": true,
      "has_prev": false
    }
  },
  "total_count": null
}
```

**Field notes**

- `points` is always returned as an **absolute value** (positive), regardless of earn vs redeem.
  Use the `type` field to determine direction.
- `date` is formatted `DD/MM/YY HH:mm` in the **Asia/Muscat** timezone.
- Only transactions from the **last 12 months** are returned.

**Error cases**

| HTTP | Message | Cause |
|------|---------|-------|
| `400` | `customer_id is required` | `customer_id` missing. |
| `404` | `Customer not found` | No customer with the given `customer_id`. |
| `401` | Auth message | Missing/invalid API key. |
| `500` | `Internal server error` | Unexpected server error. |

**curl**

```bash
curl -X POST "{{BASE_URL}}/api/v1/khedmah-sdk/transaction-history" \
  -H "api-key: {{API_KEY}}" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "KHEDMAH-100245",
    "page": 1,
    "limit": 20
  }'
```

---

## 6. Error Codes Reference

| HTTP status | Meaning | When it occurs |
|-------------|---------|----------------|
| `200` | Success | Request processed successfully. |
| `400` | Bad Request | Missing/invalid field, validation failure, duplicate transaction, insufficient points, unknown criteria, unsupported payment method, already-cancelled redemption, customer/transaction mismatch. |
| `401` | Unauthorized | API key missing or invalid. |
| `404` | Not Found | Customer, redemption transaction, or App Type not found. |
| `500` | Internal Server Error | Unexpected server-side failure. |

Note: most errors use the standard envelope (`status`, `message`, `data`, `total_count`).
**Validation errors** (`400`) use the alternate `{ success, message, errors[] }` shape — see §4.

---

## 7. Appendix — Reference Values

### Transaction types (`type` field)

| Value | Meaning |
|-------|---------|
| `earn` | Points earned. |
| `redeem` | Points redeemed. |
| `adjust` | Points adjusted (includes redemption cancellations). |
| `expire` | Points expired. |
| `tier_upgrade` | Customer tier upgraded. |
| `tier_downgrade` | Customer tier downgraded. |
| `offer-redeem` | Offer / coupon redeemed. |

### Transaction statuses (`status` field)

`pending` · `completed` · `rejected` · `cancelled` · `failed` · `expired`

### Server-configured values

The following values are configured on the loyalty platform and must be **agreed with the
loyalty team** before integration:

- **`criteria_code`** — point-earning criteria identifiers used in `add-points`.
- **`payment_method`** — payment methods supported per criteria.
- **`requested_by`** — must match a configured **App Type** name.

---

*End of document.*
