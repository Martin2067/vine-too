# Vine:too – Security

## Security by Design

Bezpečnost je součástí návrhu aplikace od prvního řádku kódu.

## Zásady

- Frontend není důvěryhodný.
- Každý vstup se validuje na backendu.
- Každá autorizace se ověřuje na backendu.
- SQL používá parametrizované dotazy.
- Hesla se ukládají pouze pomocí bezpečného password hashingu.
- Tajné klíče a hesla nesmí být v Git repozitáři.
- Produkce používá výhradně HTTPS.
- Administrace bude chráněna MFA.
- Citlivé operace budou auditovány.
- Přístupová práva budou používat princip nejnižšího oprávnění.
- Bezpečnostní kontrolu nesmí být možné obejít změnou JS nebo API requestu.
- Platební údaje karet Vine:too neukládá.

## Povinné kontroly

Každá nová funkcionalita musí být posouzena z hlediska:

- autentizace
- autorizace
- validace vstupů
- XSS
- CSRF
- SQL injection
- command injection
- rate limiting
- brute-force ochrany
- session security
- ochrany osobních údajů
- logování
- bezpečných chybových odpovědí

## HTTP security

Budeme používat mimo jiné:

- Content-Security-Policy
- Strict-Transport-Security
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy

## Cookies

Citlivé cookies:

- HttpOnly
- Secure
- SameSite

## Dependencies

Pravidelně kontrolovat závislosti na známé zranitelnosti.
Nepoužívané závislosti odstranit.