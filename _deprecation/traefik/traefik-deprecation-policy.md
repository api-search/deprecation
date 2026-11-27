---
api_specs:
- filename: traefik-health-api-openapi.yml
  format: yaml
  label: Traefik Labs Health API
  slug: traefik-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traefik/openapi/traefik-health-api-openapi.yml
- filename: traefik-http-api-openapi.yml
  format: yaml
  label: Traefik Labs HTTP API
  slug: traefik-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traefik/openapi/traefik-http-api-openapi.yml
- filename: traefik-overview-api-openapi.yml
  format: yaml
  label: Traefik Labs Overview API
  slug: traefik-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traefik/openapi/traefik-overview-api-openapi.yml
- filename: traefik-tcp-api-openapi.yml
  format: yaml
  label: Traefik Labs TCP API
  slug: traefik-tcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traefik/openapi/traefik-tcp-api-openapi.yml
- filename: traefik-udp-api-openapi.yml
  format: yaml
  label: Traefik Labs UDP API
  slug: traefik-udp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traefik/openapi/traefik-udp-api-openapi.yml
- filename: traefik-entry-points-api-openapi.yml
  format: yaml
  label: Traefik Labs Entry Points API
  slug: traefik-entry-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traefik/openapi/traefik-entry-points-api-openapi.yml
claim_count: 3
description: ''
doc:
  announcement_channels:
  - channel: other
    text: an announcement will be made publicly
  breaking_change_definition:
    text: null
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: 6 months
    text: Every minor is supported for 6 months from its GA release date, which means several minor versions can be supported at the same time
  versioning_scheme:
    text: The Traefik Proxy project follows the semantic versioning scheme and maintains a separate branch for each minor version.
    value: semantic versioning
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Traefik Labs
provenance_date: '2026-11-10'
provider_name: Traefik Labs
provider_slug: traefik
slug: traefik-deprecation-policy
source_date: '2026-11-10'
source_filename: traefik-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://doc.traefik.io/traefik/deprecation/releases/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Traefik Labs\naid: traefik\nurl: https://doc.traefik.io/traefik/deprecation/releases/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: 6 months\n  text: Every minor is supported for 6 months from its GA release date, which means several minor versions can be\n    supported at the same time\nannouncement_channels:\n- channel: other\n  text: an announcement will be made publicly\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: semantic versioning\n  text: The Traefik Proxy project follows the semantic versioning\
  \ scheme and maintains a separate branch for each\n    minor version.\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/traefik/deprecation/traefik-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
summary_line: 3 quoted statements, read from Traefik Labs's own page on 2026-11-10.
synthetic: false
tags:
- AI Gateway
- API Gateway
- API Management
- Developer Portal
- GitOps
- Kubernetes
- Load Balancer
- MCP Gateway
- Open Source
- Reverse Proxy
- WAF
---
