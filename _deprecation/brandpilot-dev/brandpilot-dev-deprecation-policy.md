---
api_specs:
- filename: brandpilot-dev-openapi-generated.yml
  format: yaml
  label: BrandPilot API
  slug: brandpilot-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandpilot-dev/openapi/_ae-authored/brandpilot-dev-openapi-generated.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Every change is also listed in the changelog .
  breaking_change_definition:
    text: null
  headers:
    deprecation: true
    sunset: true
    text: 'Deprecation: @1792627200 Sunset: Tue, 15 Dec 2026 00:00:00 GMT'
  minimum_notice:
    period: null
    text: null
  support_window:
    period: 14 December 2026
    text: v1 keeps working until 14 December 2026 and answers 410 from 15 December 2026.
  versioning_scheme:
    text: Replace /api/v1/ with /api/v2/ in every call
    value: path (/api/v1, /api/v2)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: BrandPilot
provenance_date: '2026-11-09'
provider_name: BrandPilot
provider_slug: brandpilot-dev
slug: brandpilot-dev-deprecation-policy
source_date: '2026-11-09'
source_filename: brandpilot-dev-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://brandpilot.dev/docs/developers/migration-v2
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: BrandPilot\naid: brandpilot-dev\nurl: https://brandpilot.dev/docs/developers/migration-v2\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: 14 December 2026\n  text: v1 keeps working until 14 December 2026 and answers 410 from 15 December 2026.\nannouncement_channels:\n- channel: changelog\n  text: Every change is also listed in the changelog .\nheaders:\n  deprecation: true\n  sunset: true\n  text: 'Deprecation: @1792627200 Sunset: Tue, 15 Dec 2026 00:00:00 GMT'\nversioning_scheme:\n  value: path (/api/v1, /api/v2)\n  text: Replace /api/v1/ with /api/v2/\
  \ in every call\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/brandpilot-dev/deprecation/brandpilot-dev-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- headers
- versioning_scheme
summary_line: 4 quoted statements, read from BrandPilot's own page on 2026-11-09.
synthetic: false
tags:
- Branding
- Design
- Software-as-a-Service
- Marketing
---
