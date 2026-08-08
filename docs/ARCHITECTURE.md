# Vine:too – Architecture

## Cíl
Moderní, profesionální, plně responzivní a bezpečný e-commerce systém.

## Principy
1. Moderní technologie
2. Profesionální architektura
3. Mobile First
4. Security by Design
5. Žádné hardcoded bypassy a výjimky
6. API First
7. Testovatelnost
8. SEO by Design
9. Znovupoužitelnost
10. Udržovatelnost

## Technologie

### Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS

### Backend
- PHP
- REST API

### Databáze
- MySQL

## Architektura

Browser
↓
Next.js frontend
↓
REST API
↓
PHP backend
↓
MySQL
↓
Lagermann integration

Frontend nikdy nepřistupuje přímo k databázi.

## Hlavní zásada
Vine:too je primární cíl.

Kód však nebude zbytečně závislý na konkrétních názvech kategorií,
barvách, textech nebo obchodních pravidlech, pokud je lze řešit konfigurací.