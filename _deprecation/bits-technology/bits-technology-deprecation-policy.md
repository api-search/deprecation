---
api_specs:
- filename: bits-technology-openapi-generated.yml
  format: yaml
  label: Bits Technology API
  slug: bits-technology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bits-technology/openapi/_ae-authored/bits-technology-openapi-generated.yml
- filename: bits-technology-applications-api-openapi.yml
  format: yaml
  label: Bits Technology Applications API
  slug: bits-technology-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bits-technology/openapi/bits-technology-applications-api-openapi.yml
- filename: bits-technology-oauth2-api-openapi.yml
  format: yaml
  label: Bits Technology Oauth2 API
  slug: bits-technology-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bits-technology/openapi/bits-technology-oauth2-api-openapi.yml
claim_count: 5
description: ''
doc:
  breaking_change_definition:
    text: When an endpoint implements a breaking change (in the request and/or response), a new version of the API is created
  headers:
    deprecation: true
    sunset: true
    text: responses to requests for that version carry a Deprecation header ( RFC 9745 ) and a Sunset header ( RFC 8594 )
  minimum_notice:
    period: null
    text: All new API releases will be clearly communicated to Bits clients well in advance
  support_window:
    period: 3 months
    text: the previous version will be supported for a minimum of 3 months
  versioning_scheme:
    text: The Bits API leverages media type (aka MIME type) versioning.
    value: media type versioning with major.minor semantic versioning
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Bits Technology
provenance_date: '2026-11-09'
provider_name: Bits Technology
provider_slug: bits-technology
slug: bits-technology-deprecation-policy
source_date: '2026-11-09'
source_filename: bits-technology-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.bits.bi/api-reference/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Bits Technology\naid: bits-technology\nurl: https://docs.bits.bi/api-reference/versioning\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: All new API releases will be clearly communicated to Bits clients well in advance\nsupport_window:\n  period: 3 months\n  text: the previous version will be supported for a minimum of 3 months\nannouncement_channels: []\nheaders:\n  deprecation: true\n  sunset: true\n  text: responses to requests for that version carry a Deprecation header ( RFC 9745 ) and a Sunset header ( RFC\n    8594 )\nversioning_scheme:\n  value: media type versioning with\
  \ major.minor semantic versioning\n  text: The Bits API leverages media type (aka MIME type) versioning.\nbreaking_change_definition:\n  text: When an endpoint implements a breaking change (in the request and/or response), a new version of the API\n    is created\n"
source_yaml_url: https://artifacts.apis.io/bits-technology/deprecation/bits-technology-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from Bits Technology's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AML
- Compliance
- Fintech
- Europe
---
