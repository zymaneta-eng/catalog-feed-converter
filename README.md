# 📦 Multi-Supplier Catalog & YML Feed Converter (`catalog-feed-converter`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI 0.110+](https://img.shields.io/badge/FastAPI-0.110%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and API/CLI previews of the commercial `catalog-feed-converter` package (`v1.1.0`). Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

A dual-pipeline **e-commerce supplier catalog transformation, price-list normalization, and marketplace YML feed validation service** built with Python and FastAPI. It combines a structured multi-supplier catalog normalizer (deterministic SKU generation, FX & margin recalculation, canonical apparel size sorting, size-chart auto-injection, and per-storefront SEO differentiation) with a universal **XLSX / CSV / XML / YML price-list converter and rule validator for Prom.ua and Rozetka**, exposed via a **FastAPI REST API**, a built-in **web converter UI**, a **CLI runner**, and a serverless **Apify Actor**.

---

## 🎯 Who It Is For

Built for **multi-brand e-commerce merchants, dropshipping aggregators, and marketplace operators** managing heterogeneous supplier spreadsheets and XML feeds across **Prom.ua, Rozetka, and multi-storefront retail catalogs**:
- **Normalize Raw Supplier Price Lists (`XLSX`, `CSV`, `XML`, `YML`)**: Ingest spreadsheets and XML feeds encoded in `UTF-8` or `Windows-1251` (`cp1251`) with multilingual column headers, hierarchical categories, and custom `param:` attributes.
- **Pre-Validate Marketplace Feeds Before Import**: Catch missing mandatory tags, invalid prices, orphaned `parentId` references, category tree cycles, and duplicate offer IDs against Prom.ua and stricter Rozetka schemas before a marketplace rejects the feed.
- **Prevent SKU Collisions & Duplicate Storefront Indexing**: Generate deterministic internal SKUs (`Azure Atelier` + `1431` -> `AZ-1431`), skip existing store SKUs, and tailor product titles and SEO keywords per storefront (`main_store`, `boutique_alpha`, `trend_hub`).
- **Automate Multi-Currency Wholesale-to-Retail Pricing**: Convert `USD`, `EUR`, and `UAH` supplier prices using configurable FX tables and percentage markups while strictly rejecting unconfigured currency codes instead of silently assuming `1:1`.

---

## ✨ Key Features

- **Structured Catalog Normalization Engine (`transformer.py`, `models.py`, `exporters.py`)**:
  - Deterministic SKU builder (`generate_store_sku`) with batch and catalog-level deduplication (`existing_store_skus`).
  - Multi-currency retail price calculator (`calculate_retail_price`) with configurable FX rates and per-request markup overrides.
  - Canonical garment size ordering (`sort_sizes`: `XXS` through `3XL`) and automatic measurement back-filling from `STANDARD_SIZE_CHARTS` (`outerwear`, `knitwear`, `dresses`, `footwear`, `default`).
  - Storefront-specific title and keyword builder (`build_storefront_seo`) and multi-format exporters (`export_offers_yml_xml`, `export_offers_csv`, `export_offers_json`, plus `parse_supplier_xml_feed`).
- **Universal Price-List to Prom.ua / Rozetka YML Pipeline (`sources.py`, `mapping.py`, `yml.py`, `pipeline.py`)**:
  - Auto-detects `XLSX` (`openpyxl` read-only mode), `CSV` (`csv.Sniffer` across `;`, `,`, `\t`, `|`), `YML`, and generic repeating-element `XML` (`defusedxml` hardened against XML entity expansion bombs), with automatic `UTF-8` / `cp1251` decoding.
  - SSRF-safe remote URL fetcher (`fetch_url`) that validates DNS resolution on every redirect hop to block private/internal IPs and enforces configurable download size (`25 MB`) and timeout (`30s`) caps.
  - Multilingual column/tag alias mapper (`map_rows`) supporting `param:` attribute columns, category path splitting (`>`, `/`, `|`, `\` separators or YML `parentId` trees), and marketplace-specific stock tags (`quantity_in_stock` for `prom`, `stock_quantity` for `rozetka`).
- **Rule-Based YML Feed Validator (`validator.py`)**:
  - `validate_yml()` checks XML syntax, `yml_catalog` / `shop` headers, `currencies` declarations, category tree integrity (duplicate IDs, missing `parentId`, cycle detection), offer tag completeness (`RULES["prom"]` vs. stricter `RULES["rozetka"]`), positive prices, integer stock counts, `http(s)` image URLs, and duplicate offer IDs.
- **FastAPI REST Gateway & Built-In Web UI (`main.py`, `web/`)**:
  - JSON/XML/CSV catalog endpoints: `GET /health`, `GET /v1/feed/sample`, `GET /v1/feed/taxonomy`, `POST /v1/feed/transform`, `POST /v1/feed/audit`.
  - Price-list & YML endpoints: `POST /v1/yml/convert` (file upload or URL -> XML with `X-Feed-Offers` / `X-Feed-Errors` / `X-Feed-Warnings` headers, or `?format=json`) and `POST /v1/yml/validate`.
  - Zero-dependency HTML web converter & validator (`GET /`, `GET /ru`, `POST /convert`, `POST /validate`, `GET /download/{token}`) with 30-minute in-memory download tokens (50-slot bounded cache), `schema.org` JSON-LD (`SoftwareApplication`, `FAQPage`, `HowTo`), `robots.txt`, and `sitemap.xml`.
- **Serverless Apify Actor Support (`actor.py`)**:
  - Fetches `sourceUrl`, runs YML conversion or `validateOnly` checks, stores `feed.yml` and `REPORT` in the Apify Key-Value Store, optionally publishes a permanent tokenless marketplace feed URL via a named Key-Value Store (`feedStoreName`), pushes row/validation issues to the dataset, and emits pay-per-event monetization events (`feed-generated`, `offer-processed`).

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Inputs["Supplier Inputs"]
        JSON_IN["Structured Supplier Items\n(SupplierProductInput JSON)"]
        FILES["Raw Price Lists & Feeds\n(XLSX / CSV / XML / YML via File or URL)"]
    end

    subgraph Core["Core Processing Package (src/catalog_feed_converter)"]
        MAIN["FastAPI Gateway & Web Router\n(main.py + web/routes.py)"]
        TRANS["Catalog Normalizer\n(transformer.py: SKU, FX, Sizes, SEO)"]
        SRC["Safe Fetcher & Source Parser\n(sources.py: UTF-8 / cp1251, SSRF Guard)"]
        MAP["Alias & Category Mapper\n(mapping.py: map_rows)"]
        YML["Prom / Rozetka YML Builder\n(yml.py: CategoryTree + build_yml)"]
        VAL["YML Rule Validator\n(validator.py: validate_yml)"]
    end

    subgraph Outputs["Exports & Integrations"]
        EXP["Multi-Format Exporters\n(exporters.py: YML XML / CSV / JSON)"]
        WEB_DL["Web Result Report &\n30-Min In-Memory YML Download"]
        ACTOR["Apify Actor Runner\n(actor.py: Key-Value Store & Dataset)"]
        CLI["CLI Demo & File Exporter\n(cli.py)"]
    end

    JSON_IN --> MAIN
    FILES --> MAIN
    FILES --> ACTOR
    MAIN --> TRANS
    CLI --> TRANS
    TRANS --> EXP
    MAIN --> SRC
    ACTOR --> SRC
    SRC --> MAP
    MAP --> YML
    YML --> VAL
    VAL --> WEB_DL
    VAL --> ACTOR
```

---

## 🔄 Feed Transformation & YML Validation Flows

```mermaid
sequenceDiagram
    participant C as Client (API / Web / Actor)
    participant G as FastAPI / Pipeline (main.py / pipeline.py)
    participant S as sources.py + mapping.py
    participant E as transformer.py / yml.py
    participant V as exporters.py / validator.py

    alt Structured Catalog API (POST /v1/feed/transform)
        C->>G: TransformRequest (items, output_format, margin_pct, storefront_id, existing_skus)
        G->>E: convert_supplier_feed(items, FeedConfig)
        E-->>G: ConversionBatchResult (offers, audit_log)
        G->>V: export_offers_yml_xml() / export_offers_csv() / TransformResponse
        V-->>C: 200 OK (application/json, application/xml, or text/csv)
    else Price-List to Marketplace YML (POST /v1/yml/convert)
        C->>G: Upload file or source URL (target="prom" or "rozetka", markup, source_currency)
        G->>S: fetch_url() / parse_source(), then map_rows()
        S-->>E: Normalized FeedItem list + RowIssue list
        E->>V: build_yml(target), then validate_yml(yml, target)
        V-->>C: Validated yml_catalog XML + ValidationReport summary
    end
```

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains architecture documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # installs `src/catalog_feed_converter` and the `catalog-feed-converter` CLI script
cp .env.example .env
```

*(Optional)* To run the Apify Actor entry point (`catalog_feed_converter.actor`), install the `actor` extra:

```bash
pip install -e ".[actor]"
```

### 2. Run the Multi-Supplier CLI Demo & Export Feeds

```bash
python -m catalog_feed_converter.cli --run-demo \
  --storefront main_store \
  --export-xml data/feeds/catalog.xml \
  --export-csv data/feeds/catalog.csv \
  --export-json data/feeds/catalog.json
```

Supported CLI flags (`catalog-feed-converter --help`):
- `--run-demo` — run conversion on the built-in 5-item multi-supplier catalog fixture (`sample_data.py`) and print offer pricing plus the audit log.
- `--storefront {main_store,boutique_alpha,trend_hub}` — select storefront SEO title and keyword profile (default: `main_store`).
- `--margin-pct MARGIN_PCT` — override `DEFAULT_MARGIN_PCT` retail markup percentage.
- `--export-xml XML_PATH` — write `<yml_catalog>` XML feed to disk.
- `--export-csv CSV_PATH` — write flat marketplace CSV feed to disk.
- `--export-json JSON_PATH` — write structured JSON offers to disk.

### 3. Launch the FastAPI REST Service & Web Converter UI

```bash
uvicorn catalog_feed_converter.main:app --host 127.0.0.1 --port 8000 --reload
```

- **Web YML Converter & Validator UI**: `http://127.0.0.1:8000/` (and `/ru`)
- **Interactive OpenAPI / Swagger UI**: `http://127.0.0.1:8000/docs`
- **Health Probe**: `http://127.0.0.1:8000/health`

Example `POST /v1/feed/transform` request:

```bash
curl -X POST "http://127.0.0.1:8000/v1/feed/transform" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {
        "supplier_name": "Azure Atelier",
        "model_code": "2001",
        "raw_title": "Wool Blend Classic Coat",
        "wholesale_price": 100.0,
        "currency": "USD",
        "supplier_category": "Outerwear",
        "sizes": ["M", "S", "L"],
        "colors": ["camel"],
        "image_urls": ["https://example.com/images/2001.jpg"]
      }
    ],
    "output_format": "json",
    "margin_pct": 35.0,
    "storefront_id": "main_store",
    "existing_skus": ["AZ-1431"]
  }'
```

Example `POST /v1/yml/convert` price-list upload request:

```bash
curl -X POST "http://127.0.0.1:8000/v1/yml/convert?format=json" \
  -F "file=@supplier_pricelist.xlsx" \
  -F "target=rozetka" \
  -F "source_currency=USD" \
  -F "markup=25"
```

### 4. Containerized Deployment (Docker Compose)

```bash
docker compose up -d --build
```

Binds `127.0.0.1:${WEB_PORT:-8000}:8000` with an active `/health` check (`Dockerfile` runs as non-root `app` user on `python:3.12-slim`; an optional `docker-compose.tunnel.yml` overlay is included in the package for Cloudflare Tunnel ingress).

---

## ⚙️ Configuration (`.env`)

| Variable | Code Default | Description |
|----------|--------------|-------------|
| `TARGET_CURRENCY` | `UAH` | Target retail currency code written to converted offers and `<currencies>`. |
| `DEFAULT_MARGIN_PCT` | `35.0` | Default retail markup percentage applied by `convert_supplier_feed()`. |
| `FX_RATES` | `UAH:1.0,USD:41.5,EUR:45.0` | Comma-separated `CURRENCY:RATE` conversion table to `TARGET_CURRENCY`. |
| `FEED_OUTPUT_DIR` | `data/feeds` | Default output directory path (`FeedConfig.output_dir`). |
| `SHOP_NAME` | `My Shop` | Store `<name>` written inside `<shop>` of generated YML feeds. |
| `SHOP_COMPANY` | `""` (falls back to `SHOP_NAME`) | Legal company `<company>` written inside `<shop>` of generated YML feeds. |
| `SHOP_URL` | `""` | Storefront `<url>` written inside `<shop>` when provided. |
| `YML_MARKUP_PCT` | `0.0` | Default percentage markup added to prices in the YML price-list converter (`yml.py`). |
| `DEFAULT_CATEGORY` | Localized `"Other"` label | Fallback category assigned to price-list rows without a category column. |
| `MAX_DOWNLOAD_MB` | `25.0` | Maximum allowed file upload or remote URL download size in megabytes. |
| `DOWNLOAD_TIMEOUT_SEC` | `30.0` | HTTP timeout in seconds when fetching a supplier price list or YML feed by URL. |
| `SITE_URL` | `http://localhost:8000` | Public base URL used for canonical links, `hreflang`, `robots.txt`, and `sitemap.xml`. |
| `WEB_FREE_OFFERS` | `1000` | Maximum offers allowed per web UI conversion before displaying the Apify Actor notice. |
| `APIFY_ACTOR_URL` | `""` | Optional Apify Store URL linked when a web conversion exceeds `WEB_FREE_OFFERS`. |
| `OG_IMAGE_URL` | `""` | Optional OpenGraph preview image URL for the web landing pages. |

---

## 🖥 Sample CLI Output

```text
$ python -m catalog_feed_converter.cli --run-demo
=== Catalog Feed Converter (main_store) ===
Input Supplier Items: 5 | Imported: 4 | Skipped Existing SKUs: 1 | Rejected: 0

  AZ-1431  | 1850.00 UAH ->  2497.50 UAH | Sizes: S, M, L, XL    | Double-Breasted Autumn Wool Trench Coat (Camel, Graphite) (AZ-1431)
  NO-809   |   42.00 USD ->  2353.05 UAH | Sizes: XS, S, M, L    | Oversized Merino Cable-Knit Cardigan (Ivory, Forest Green) (NO-809)
  MI-552   |   58.00 EUR ->  3523.50 UAH | Sizes: S, M, L        | Pleated Midi Silk-Blend Evening Dress (Emerald, Midnight Blue) (MI-552)
  ST-310   | 1450.00 UAH ->  1957.50 UAH | Sizes: 38, 39, 40, 41 | Chelsea Leather Ankle Boots (Espresso Brown) (ST-310)

--- Feed Audit Log ---
  [SKIPPED_EXISTING] AZ-1200  (Azure Atelier): SKU 'AZ-1200' already exists in target store catalog; skipped to prevent duplicate.
  [IMPORTED        ] AZ-1431  (Azure Atelier): Converted & priced at 2497.50 UAH.
  [IMPORTED        ] NO-809   (Nordic Knit): Converted & priced at 2353.05 UAH.
  [IMPORTED        ] MI-552   (Milano Linea): Converted & priced at 3523.50 UAH.
  [WARNING         ] ST-310   (StepForward Footwear): Offer has no image_urls attached; placeholder recommended before publishing.
  [IMPORTED        ] ST-310   (StepForward Footwear): Converted & priced at 1957.50 UAH.
```

---

## 🧪 Running Tests & Linter

The automated test suite (`30` tests across `tests/test_transformer_and_exporters.py`, `tests/test_yml_pipeline.py`, and `tests/test_swagger_examples.py`) covers SKU deduplication, FX pricing, CSV/XLSX/YML parsing (`UTF-8` & `cp1251`), XML bomb rejection, SSRF private-IP blocking, Prom.ua vs. Rozetka validation rules, FastAPI/web routes, OpenAPI schema examples, and Apify Actor jobs:

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations

- **Legacy `.xls` Workbooks**: Binary Excel 97–2003 `.xls` files are explicitly rejected with a prompt to save the price list as `.xlsx` or `.csv`.
- **Ephemeral Web Downloads**: The web UI processes uploads in memory without a database; generated YML download tokens expire after 30 minutes (or after 50 concurrent conversion slots rotate). For scheduled recurring refreshes and permanent feed URLs, use the REST API, CLI cron jobs, or the Apify Actor (`feedStoreName`).

---

## 🖼️ User Interface & System Preview

*Captured directly from the FastAPI Swagger/OpenAPI interface, CLI runner, and pytest verification suite.*

![FastAPI Swagger UI overview showing Health, Catalog, and Taxonomy endpoints and Pydantic schemas](screenshots/03_api_docs.png)

![Swagger UI execution of POST /v1/feed/transform returning normalized MarketplaceOffer JSON](screenshots/03_api_call2_post-v1-feed-transform.png)

![CLI help output showing --run-demo, --storefront, --margin-pct, and XML/CSV/JSON export flags](screenshots/04_cli_1.png)

All screenshots (5): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your existing infrastructure, custom business rules, and SLA monitoring within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.
