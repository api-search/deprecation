---
api_specs:
- filename: highnote-graph-ql-api-openapi.yml
  format: yaml
  label: Highnote Graph QL API
  slug: highnote-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highnote/openapi/highnote-graph-ql-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: All additive changes are recorded in the API changelog.
  - channel: status
    text: the Highnote team will then communicate update(s) to you through the Highnote status page.
  breaking_change_definition:
    text: Breaking changes refer to modifications to notifications and/or Highnote's API schema that alter existing behavior in a way that may cause existing client applications and integrations to break or malfunction.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 90 days
    text: Highnote provides 90 days notice before releasing breaking changes.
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
name: Highnote
provenance_date: '2026-11-09'
provider_name: Highnote
provider_slug: highnote
slug: highnote-deprecation-policy
source_date: '2026-11-09'
source_filename: highnote-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.highnote.com/docs/developers/api/status-changes
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Highnote\naid: highnote\nurl: https://docs.highnote.com/docs/developers/api/status-changes\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 90 days\n  text: Highnote provides 90 days notice before releasing breaking changes.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: All additive changes are recorded in the API changelog.\n- channel: status\n  text: the Highnote team will then communicate update(s) to you through the Highnote status page.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text:\
  \ null\nbreaking_change_definition:\n  text: Breaking changes refer to modifications to notifications and/or Highnote's API schema that alter existing\n    behavior in a way that may cause existing client applications and integrations to break or malfunction.\n"
source_yaml_url: https://artifacts.apis.io/highnote/deprecation/highnote-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- breaking_change_definition
summary_line: 4 quoted statements, read from Highnote's own page on 2026-11-09.
synthetic: false
tags:
- Card Issuing
- Card Acquiring
- Embedded Finance
- Banking as a Service
- Fintech
- Payments
- GraphQL
- Ledger
- Credit
- Money Movement
- ACH
- KYC
- United States
---
