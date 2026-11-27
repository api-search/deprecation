---
api_specs:
- filename: factiva-apis
  format: yaml
  label: Factiva Snapshots API
  slug: factiva-snapshots-api
  spec_type: Postman
  url: https://www.postman.com/dj-cse/dow-jones-apis/documentation/l9tpql6/factiva-apis
- filename: factiva-apis
  format: yaml
  label: Factiva Streams API
  slug: factiva-streams-api
  spec_type: Postman
  url: https://www.postman.com/dj-cse/dow-jones-apis/documentation/l9tpql6/factiva-apis
- filename: factiva-apis
  format: yaml
  label: Factiva Extractions API
  slug: factiva-extractions-api
  spec_type: Postman
  url: https://www.postman.com/dj-cse/dow-jones-apis/documentation/l9tpql6/factiva-apis
- filename: factiva-apis
  format: yaml
  label: Factiva Analytics API
  slug: factiva-analytics-api
  spec_type: Postman
  url: https://www.postman.com/dj-cse/dow-jones-apis/documentation/l9tpql6/factiva-apis
- filename: factiva-apis
  format: yaml
  label: Factiva DJID Taxonomy API
  slug: factiva-djid-taxonomy-api
  spec_type: Postman
  url: https://www.postman.com/dj-cse/dow-jones-apis/documentation/l9tpql6/factiva-apis
- filename: factiva-apis
  format: yaml
  label: Factiva Code API
  slug: factiva-code-api
  spec_type: Postman
  url: https://www.postman.com/dj-cse/dow-jones-apis/documentation/l9tpql6/factiva-apis
- filename: factiva-content-api-openapi.yml
  format: yaml
  label: Factiva Content API
  slug: factiva-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factiva/openapi/factiva-content-api-openapi.yml
- filename: factiva-content-search-api-openapi.yml
  format: yaml
  label: Factiva Content Search API
  slug: factiva-content-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factiva/openapi/factiva-content-search-api-openapi.yml
- filename: factiva-default-api-openapi.yml
  format: yaml
  label: Factiva Default API
  slug: factiva-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factiva/openapi/factiva-default-api-openapi.yml
- filename: factiva-editions-api-openapi.yml
  format: yaml
  label: Factiva Editions API
  slug: factiva-editions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factiva/openapi/factiva-editions-api-openapi.yml
- filename: factiva-newsletters-api-openapi.yml
  format: yaml
  label: Factiva Newsletters API
  slug: factiva-newsletters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factiva/openapi/factiva-newsletters-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: other
    text: announces any exceptions in the release notes
  breaking_change_definition:
    text: The schema and semantics of objects may become incompatible for a later beta or stable release.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: 18 months or three releases (whichever is longer in duration)
    text: 'Stable : 18 months or three releases (whichever is longer in duration)'
  versioning_scheme:
    text: Factiva APIs have three levels of versioning available.
    value: alpha, beta, stable (vX, with subversion numbers like v1.3)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Factiva
provenance_date: '2026-11-09'
provider_name: Factiva
provider_slug: factiva
slug: factiva-deprecation-policy
source_date: '2026-11-09'
source_filename: factiva-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developer.dowjones.com/documents/factiva_integration-essentials-deprecation_and_sunset-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Factiva\naid: factiva\nurl: https://developer.dowjones.com/documents/factiva_integration-essentials-deprecation_and_sunset-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: 18 months or three releases (whichever is longer in duration)\n  text: 'Stable : 18 months or three releases (whichever is longer in duration)'\nannouncement_channels:\n- channel: other\n  text: announces any exceptions in the release notes\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: alpha, beta, stable (vX, with subversion numbers\
  \ like v1.3)\n  text: Factiva APIs have three levels of versioning available.\nbreaking_change_definition:\n  text: The schema and semantics of objects may become incompatible for a later beta or stable release.\n"
source_yaml_url: https://artifacts.apis.io/factiva/deprecation/factiva-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from Factiva's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Business Intelligence
- Content Aggregation
- Enterprise Data
- Generative AI
- Market Data
- Media Monitoring
- News
- News API
- Research
- Taxonomy
---
