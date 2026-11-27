---
api_specs:
- filename: plangrid-batch-api-openapi.yml
  format: yaml
  label: PlanGrid Batch API
  slug: plangrid-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-batch-api-openapi.yml
- filename: plangrid-me-api-openapi.yml
  format: yaml
  label: PlanGrid Me API
  slug: plangrid-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-me-api-openapi.yml
- filename: plangrid-oauth-api-openapi.yml
  format: yaml
  label: PlanGrid OAuth API
  slug: plangrid-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-oauth-api-openapi.yml
- filename: plangrid-projects-api-openapi.yml
  format: yaml
  label: PlanGrid Projects API
  slug: plangrid-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-projects-api-openapi.yml
- filename: plangrid-rate-limits-api-openapi.yml
  format: yaml
  label: PlanGrid Rate Limits API
  slug: plangrid-rate-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plangrid/openapi/plangrid-rate-limits-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: email
    text: You will receive a notification via the account email when a MAJOR version is deprecated and each subsequent month you continue to use it.
  breaking_change_definition:
    text: 'we increment the: MAJOR version when we make incompatible API changes'
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: 6 month
    text: you will have a 6 month grace period to migrate to a new MAJOR version
  versioning_scheme:
    text: PlanGrid API versioning follows semantic versioning . Any PlanGrid API version will be of the form MAJOR.MINOR.PATCH .
    value: semantic versioning MAJOR.MINOR.PATCH
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: PlanGrid
provenance_date: '2026-11-10'
provider_name: PlanGrid
provider_slug: plangrid
slug: plangrid-deprecation-policy
source_date: '2026-11-10'
source_filename: plangrid-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developer.plangrid.com/reference/api-versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: PlanGrid\naid: plangrid\nurl: https://developer.plangrid.com/reference/api-versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: 6 month\n  text: you will have a 6 month grace period to migrate to a new MAJOR version\nannouncement_channels:\n- channel: email\n  text: You will receive a notification via the account email when a MAJOR version is deprecated and each subsequent\n    month you continue to use it.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: semantic versioning MAJOR.MINOR.PATCH\n  text:\
  \ PlanGrid API versioning follows semantic versioning . Any PlanGrid API version will be of the form MAJOR.MINOR.PATCH\n    .\nbreaking_change_definition:\n  text: 'we increment the: MAJOR version when we make incompatible API changes'\n"
source_yaml_url: https://artifacts.apis.io/plangrid/deprecation/plangrid-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from PlanGrid's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise
- Construction
- Construction Technology
- Project Management
- Field Reports
- Documents
- RFIs
- REST API
- Autodesk
---
