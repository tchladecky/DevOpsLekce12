# E-commerce API – Postman + Newman + GitHub Actions

Testovací sada pro e-commerce API ([FakeStore API](https://fakestoreapi.com)) postavená v Postmanu a spouštěná přes Newman v GitHub Actions.

## Obsah repozitáře

| Soubor | Popis |
|--------|-------|
| `ecommerce-api-collection.json` | Postman kolekce s 11 requesty (produkty, košíky, uživatelé) |
| `ecommerce-environment.json` | Postman prostředí s proměnnou `base_url` a pomocnými proměnnými |
| `.github/workflows/api-tests.yml` | GitHub Actions pipeline spouštějící testy přes Newman |
| `screenshot-1-products.png`, `screenshot-2-summary.png` | Screenshoty úspěšného běhu testů |
| `mock-server.js` | Pomocný lokální mock API (jen pro lokální ověření, není potřeba pro běh proti reálnému API) |

## Pokryté endpointy

**Products:** `GET /products`, `GET /products/{id}`, `GET /products/categories`, `GET /products/category/{category}`, `POST /products`, `PUT /products/{id}`, `DELETE /products/{id}`
**Carts:** `GET /carts`, `POST /carts`
**Users:** `GET /users`, `POST /users`

## Co testy ověřují

Každý request kontroluje:

1. **Status kód** – očekávaný HTTP kód (200 / 201).
2. **Response time** – globální test pro celou kolekci ověřuje, že odpověď přišla do **2000 ms**.
3. **JSON struktura** – přítomnost povinných polí (např. produkt má `id`, `title`, `price`, `category`, `rating`).
4. **Datové typy** – např. `id` je `number`, `title` je `string`, `price` je `number`.
5. **Business logika** – např. `cena > 0`, hodnocení v rozsahu 0–5, produkty patří do dotázané kategorie, email obsahuje `@`.

**Pre-request skripty** generují náhodná testovací data pro POST/PUT requesty (názvy produktů, ceny, e-maily, data košíků), takže každý běh pracuje s čerstvými daty.

## Proměnné prostředí

| Proměnná | Hodnota | Účel |
|----------|---------|------|
| `base_url` | `https://fakestoreapi.com` | Základní URL API |
| `sample_product_id` | `1` | ID produktu předávané mezi requesty |
| `sample_category` | `electronics` | Kategorie předávaná mezi requesty |

Proměnné jako `sample_product_id` a `sample_category` se za běhu dynamicky přepisují hodnotami z předchozích odpovědí (řetězení requestů).

## Lokální spuštění přes Newman

```bash
# instalace Newmanu
npm install -g newman

# spuštění proti reálnému API
newman run ecommerce-api-collection.json -e ecommerce-environment.json
```

S HTML reportem:

```bash
npm install -g newman newman-reporter-htmlextra
newman run ecommerce-api-collection.json \
  -e ecommerce-environment.json \
  --reporters cli,htmlextra \
  --reporter-htmlextra-export newman/report.html
```

## CI/CD (GitHub Actions)

Pipeline `.github/workflows/api-tests.yml` se spouští při každém push / pull requestu do `main` (a lze ji spustit ručně přes *Run workflow*). Pipeline:

1. checkoutne repozitář,
2. nainstaluje Node.js a Newman,
3. spustí kolekci proti prostředí,
4. vygeneruje CLI, HTML a JUnit report a nahraje je jako artefakt.

## Výsledek testů

Poslední lokální běh: **11 requestů, 51 assertions, 0 selhání.** Viz přiložené screenshoty.
