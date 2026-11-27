---
api_specs:
- filename: amperity-audit-events-api-openapi.yml
  format: yaml
  label: Amperity Audit Events API
  slug: amperity-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amperity/openapi/amperity-audit-events-api-openapi.yml
- filename: amperity-campaigns-api-openapi.yml
  format: yaml
  label: Amperity Campaigns API
  slug: amperity-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amperity/openapi/amperity-campaigns-api-openapi.yml
- filename: amperity-ingest-api-openapi.yml
  format: yaml
  label: Amperity Ingest API
  slug: amperity-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amperity/openapi/amperity-ingest-api-openapi.yml
- filename: amperity-segments-api-openapi.yml
  format: yaml
  label: Amperity Segments API
  slug: amperity-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amperity/openapi/amperity-segments-api-openapi.yml
- filename: amperity-workflow-api-openapi.yml
  format: yaml
  label: Amperity Workflow API
  slug: amperity-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amperity/openapi/amperity-workflow-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Monitor the changelog to know when new versions are available or when existing versions are updated or planned for deprecation.
  breaking_change_definition:
    text: A breaking change occurs when functionality within an API is modified in a way that causes integrations or applications to function abnormally or to stop working.
  headers:
    deprecation: true
    sunset: true
    text: Deprecation and Sunset headers will be added at least 6 months before a deprecation.
  minimum_notice:
    period: 6 months
    text: At least 6 months notice will be given before any supported version is marked as unsupported.
  support_window:
    period: 1 year
    text: Each version of an endpoint will be supported for at least 1 year.
  versioning_scheme:
    text: A version identifier is updated only when breaking changes occur.
    value: date-based version identifiers (e.g. 2024-04-01) plus unstable and v0 for Streaming API
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Amperity
provenance_date: '2026-11-09'
provider_name: Amperity
provider_slug: amperity
slug: amperity-deprecation-policy
source_date: '2026-11-09'
source_filename: amperity-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.amperity.com/api/versioning.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Amperity\naid: amperity\nurl: https://docs.amperity.com/api/versioning.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 6 months\n  text: At least 6 months notice will be given before any supported version is marked as unsupported.\nsupport_window:\n  period: 1 year\n  text: Each version of an endpoint will be supported for at least 1 year.\nannouncement_channels:\n- channel: changelog\n  text: Monitor the changelog to know when new versions are available or when existing versions are updated or planned\n    for deprecation.\nheaders:\n  deprecation: true\n  sunset: true\n  text: Deprecation\
  \ and Sunset headers will be added at least 6 months before a deprecation.\nversioning_scheme:\n  value: date-based version identifiers (e.g. 2024-04-01) plus unstable and v0 for Streaming API\n  text: A version identifier is updated only when breaking changes occur.\nbreaking_change_definition:\n  text: A breaking change occurs when functionality within an API is modified in a way that causes integrations\n    or applications to function abnormally or to stop working.\n"
source_yaml_url: https://artifacts.apis.io/amperity/deprecation/amperity-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Amperity's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Customer Data Platform
- CDP
- Identity Resolution
- Customer 360
- Marketing
- Data
- Profiles
- Analytics
- MCP
- Agents
- Retail
- Identity
---
