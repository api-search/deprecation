---
api_specs:
- filename: voltus-dispatches-api-openapi.yml
  format: yaml
  label: Voltus Dispatches API
  slug: voltus-dispatches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltus/openapi/voltus-dispatches-api-openapi.yml
- filename: voltus-sites-api-openapi.yml
  format: yaml
  label: Voltus Sites API
  slug: voltus-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltus/openapi/voltus-sites-api-openapi.yml
- filename: voltus-telemetry-api-openapi.yml
  format: yaml
  label: Voltus Telemetry API
  slug: voltus-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltus/openapi/voltus-telemetry-api-openapi.yml
- filename: voltus-webhooks-api-openapi.yml
  format: yaml
  label: Voltus Webhooks API
  slug: voltus-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voltus/openapi/voltus-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: We have deprecated the drop_by property seen in dispatches.sites[n].drop_by .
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
    period: null
    text: null
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Voltus
provenance_date: '2026-11-10'
provider_name: Voltus
provider_slug: voltus
slug: voltus-deprecation-policy
source_date: '2026-11-10'
source_filename: voltus-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://api.voltus.co/docs/changelog/deprecated-field-drop-by
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Voltus\naid: voltus\nurl: https://api.voltus.co/docs/changelog/deprecated-field-drop-by\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: We have deprecated the drop_by property seen in dispatches.sites[n].drop_by .\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/voltus/deprecation/voltus-deprecation-policy.yml
stated_fields:
- announcement_channels
summary_line: 1 quoted statement, read from Voltus's own page on 2026-11-10.
synthetic: false
tags:
- Energy
- United States
- Electricity
- Demand Response
- Virtual Power Plant
- DER
- Grid
- Energy Markets
- Flexibility
- Energy Storage
- OpenADR
- Telemetry
---
