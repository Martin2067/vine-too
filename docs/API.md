# Vine:too – API

## Princip

Frontend komunikuje s obchodní logikou pouze přes API.

## Formát

REST API

Content-Type:

application/json
Základ URL bych navrhl:

/api/v1/

Budoucí struktura například:

GET    /api/v1/products
GET    /api/v1/products/{id}
GET    /api/v1/categories

POST   /api/v1/cart
POST   /api/v1/orders

POST   /api/v1/auth/login
POST   /api/v1/auth/logout

GET    /api/v1/account/orders

A dál:

## Pravidla

- API je verzované.
- Všechny vstupy jsou validovány.
- Chybové odpovědi mají jednotný formát.
- HTTP status codes se používají správně.
- Autorizace je vždy ověřována na backendu.
- Interní chyby serveru se neposílají klientovi.
- Citlivé endpointy mají rate limiting.