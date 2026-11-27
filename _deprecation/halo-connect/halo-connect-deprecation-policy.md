---
api_specs:
- filename: halo-connect-fhir-api-openapi.yml
  format: yaml
  label: Halo Connect FHIR API
  slug: halo-connect-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-fhir-api-openapi.yml
- filename: halo-connect-registered-queries-api-openapi.yml
  format: yaml
  label: Halo Connect Registered Queries API
  slug: halo-connect-registered-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-registered-queries-api-openapi.yml
- filename: halo-connect-sites-api-openapi.yml
  format: yaml
  label: Halo Connect Sites API
  slug: halo-connect-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-sites-api-openapi.yml
- filename: halo-connect-sql-passthrough-api-openapi.yml
  format: yaml
  label: Halo Connect SQL Passthrough API
  slug: halo-connect-sql-passthrough-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-sql-passthrough-api-openapi.yml
- filename: halo-connect-tokens-api-openapi.yml
  format: yaml
  label: Halo Connect Tokens API
  slug: halo-connect-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-tokens-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: email
    text: Direct email notification to subscribers
  - channel: changelog
    text: Halo Connect Release Notes in our Staging Public Documentation
  - channel: changelog
    text: Halo Connect Release Notes in our Production Public Documentation
  breaking_change_definition:
    text: Breaking Changes are any changes that would result in an action by a consumer of the Halo Cloud API to make changes to their code to avoid a disruption in service.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: Deprecated resources will maintain backwards compatibility until the resource is removed from our service.
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Halo Connect
provenance_date: '2026-11-09'
provider_name: Halo Connect
provider_slug: halo-connect
slug: halo-connect-deprecation-policy
source_date: '2026-11-09'
source_filename: halo-connect-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://haloconnect.io/sla
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Halo Connect\naid: halo-connect\nurl: https://haloconnect.io/sla\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: Deprecated resources will maintain backwards compatibility until the resource is removed from our service.\nannouncement_channels:\n- channel: email\n  text: Direct email notification to subscribers\n- channel: changelog\n  text: Halo Connect Release Notes in our Staging Public Documentation\n- channel: changelog\n  text: Halo Connect Release Notes in our Production Public Documentation\nheaders:\n  deprecation: null\n  sunset:\
  \ null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: Breaking Changes are any changes that would result in an action by a consumer of the Halo Cloud API to make\n    changes to their code to avoid a disruption in service.\n"
source_yaml_url: https://artifacts.apis.io/halo-connect/deprecation/halo-connect-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- breaking_change_definition
summary_line: 5 quoted statements, read from Halo Connect's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Australia
- FHIR
- HL7
- Interoperability
- Electronic Health Records
- Practice Management
- Primary Care
- AU Base
- Health Data
---
