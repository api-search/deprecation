---
api_specs:
- filename: carsxe-specifications-api-openapi.yml
  format: yaml
  label: CarsXE Specifications API
  slug: carsxe-specifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-specifications-api-openapi.yml
- filename: carsxe-market-value-api-openapi.yml
  format: yaml
  label: CarsXE Market Value API
  slug: carsxe-market-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-market-value-api-openapi.yml
- filename: carsxe-recalls-api-openapi.yml
  format: yaml
  label: CarsXE Recalls API
  slug: carsxe-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-recalls-api-openapi.yml
- filename: carsxe-history-api-openapi.yml
  format: yaml
  label: CarsXE History API
  slug: carsxe-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-history-api-openapi.yml
- filename: carsxe-images-api-openapi.yml
  format: yaml
  label: CarsXE Images API
  slug: carsxe-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-images-api-openapi.yml
- filename: carsxe-recognition-api-openapi.yml
  format: yaml
  label: CarsXE Recognition API
  slug: carsxe-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-recognition-api-openapi.yml
- filename: carsxe-year-make-model-api-openapi.yml
  format: yaml
  label: CarsXE Year Make Model API
  slug: carsxe-year-make-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-year-make-model-api-openapi.yml
- filename: carsxe-lien-theft-api-openapi.yml
  format: yaml
  label: CarsXE Lien & Theft API
  slug: carsxe-lien-theft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-lien-theft-api-openapi.yml
- filename: carsxe-auth-api-openapi.yml
  format: yaml
  label: CarsXE Auth API
  slug: carsxe-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-auth-api-openapi.yml
- filename: carsxe-plate-decoder-api-openapi.yml
  format: yaml
  label: CarsXE Plate Decoder API
  slug: carsxe-plate-decoder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-plate-decoder-api-openapi.yml
claim_count: 4
description: ''
doc:
  breaking_change_definition:
    text: Changed parameter semantics or response shapes only ever ship under a new version prefix.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: if one is ever scheduled, it will be announced well in advance
  support_window:
    period: null
    text: There is currently no retirement date for any v1 endpoint
  versioning_scheme:
    text: CarsXE versions the API in the URL path
    value: URL path
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: CarsXE
provenance_date: '2026-11-09'
provider_name: CarsXE
provider_slug: carsxe
slug: carsxe-deprecation-policy
source_date: '2026-11-09'
source_filename: carsxe-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.carsxe.com/docs/guides/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: CarsXE\naid: carsxe\nurl: https://docs.carsxe.com/docs/guides/versioning\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: if one is ever scheduled, it will be announced well in advance\nsupport_window:\n  period: null\n  text: There is currently no retirement date for any v1 endpoint\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: URL path\n  text: CarsXE versions the API in the URL path\nbreaking_change_definition:\n  text: Changed parameter semantics or response shapes only ever ship under a new version prefix.\n"
source_yaml_url: https://artifacts.apis.io/carsxe/deprecation/carsxe-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from CarsXE's own page on 2026-11-09.
synthetic: false
tags:
- Automotive
- Vehicles
- VIN
- Vehicle Data
- License Plate
- OCR
- Automobiles
- Recalls
- Market Value
- Vehicle History
- MCP
- Agents
---
