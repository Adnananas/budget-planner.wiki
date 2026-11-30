# API Reference

Base URL (local): `http://localhost:8080/api`

All data endpoints need the header `X-User-Id` with the anonymous user ID. Each user only sees their own data.

| Action | Method and path | Header | Body | Response |
|---|---|---|---|---|
| Create anonymous user | `POST /users` | none | none | `201`, `{ "id": "<uuid>" }` |
| Add transaction | `POST /transactions` | `X-User-Id` | see below | `201`, the created transaction |
| List transactions | `GET /transactions` | `X-User-Id` | none | list, newest first |
| Get balance | `GET /balance` | `X-User-Id` | none | `{ "balance": 70.00 }` |

## Request body for a transaction

```json
{
  "type": "EXPENSE",
  "amount": 30.50,
  "date": "2026-11-25",
  "description": "Lunch",
  "category": "Food"
}
```

| Field | Rules |
|---|---|
| `type` | `INCOME` or `EXPENSE`, required |
| `amount` | greater than 0, rounded to 2 decimals (from v1.0.1) |
| `date` | optional, default is today |
| `description` | optional |
| `category` | required for `EXPENSE`, optional for `INCOME` |

## Errors

Invalid input returns `400` with a body like `{ "error": "Amount must be greater than zero" }`.

## Balance

Balance = sum of all income minus sum of all expenses.
