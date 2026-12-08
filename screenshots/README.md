# Screenshots

### Automated Test Suite Execution (`python -m pytest -q`)

![Terminal output of pytest running core catalog feed converter checks (8 passed in 2.34s)](01_tests.png)

### FastAPI Swagger UI: `POST /v1/feed/audit` Request & Validation Response

![Swagger UI execution of POST /v1/feed/audit validating an Azure Atelier coat item and returning HTTP 200 AuditResponse](03_api_call1_post-v1-feed-audit.png)

### FastAPI Swagger UI: `POST /v1/feed/transform` Request & Normalized Offer Output

![Swagger UI execution of POST /v1/feed/transform converting a USD supplier item into a UAH MarketplaceOffer with sorted sizes and injected size chart](03_api_call2_post-v1-feed-transform.png)

### FastAPI OpenAPI 3.1 / Swagger UI Documentation (`/docs`)

![FastAPI Swagger UI overview showing Health, Catalog, and Taxonomy endpoints and Pydantic data schemas](03_api_docs.png)

### CLI Help & Export Options (`python -m catalog_feed_converter.cli --help`)

![Terminal output of catalog-feed-converter CLI help showing --run-demo, --storefront, --margin-pct, --export-xml, --export-csv, and --export-json](04_cli_1.png)
