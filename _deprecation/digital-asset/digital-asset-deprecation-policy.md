---
api_specs:
- filename: digital-asset-common-api-openapi.yml
  format: yaml
  label: Digital Asset Common API
  slug: digital-asset-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digital-asset/openapi/digital-asset-common-api-openapi.yml
- filename: digital-asset-operator-api-openapi.yml
  format: yaml
  label: Digital Asset Operator API
  slug: digital-asset-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digital-asset/openapi/digital-asset-operator-api-openapi.yml
- filename: digital-asset-public-api-openapi.yml
  format: yaml
  label: Digital Asset Public API
  slug: digital-asset-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digital-asset/openapi/digital-asset-public-api-openapi.yml
- filename: digital-asset-registry-api-openapi.yml
  format: yaml
  label: Digital Asset Registry API
  slug: digital-asset-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digital-asset/openapi/digital-asset-registry-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: other
    text: Deprecation of the old version, as well as the target upgrade path for integrations, is communicated as part of the release notes.
  breaking_change_definition:
    text: The major version is incremented when there are breaking changes that require an extensive contract migration.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: two minor versions
    text: At any given time, we strive to support the two minor versions before the current release.
  versioning_scheme:
    text: Registry App versions are numbered using an X.Y format.
    value: X.Y
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Digital Asset
provenance_date: '2026-11-09'
provider_name: Digital Asset
provider_slug: digital-asset
slug: digital-asset-deprecation-policy
source_date: '2026-11-09'
source_filename: digital-asset-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.digitalasset.com/registry/releases/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Digital Asset\naid: digital-asset\nurl: https://docs.digitalasset.com/registry/releases/versioning\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: two minor versions\n  text: At any given time, we strive to support the two minor versions before the current release.\nannouncement_channels:\n- channel: other\n  text: Deprecation of the old version, as well as the target upgrade path for integrations, is communicated as\n    part of the release notes.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: X.Y\n  text:\
  \ Registry App versions are numbered using an X.Y format.\nbreaking_change_definition:\n  text: The major version is incremented when there are breaking changes that require an extensive contract migration.\n"
source_yaml_url: https://artifacts.apis.io/digital-asset/deprecation/digital-asset-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from Digital Asset's own page on 2026-11-09.
synthetic: false
tags:
- Blockchain
- Tokenization
- Digital Assets
- Financial Services
- Distributed Ledger
- Smart Contracts
- Capital Markets
- Canton Network
- Daml
- Stablecoins
- A2A
---
