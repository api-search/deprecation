---
api_specs:
- filename: hagglebee-accounts-api-openapi.yml
  format: yaml
  label: Hagglebee Accounts API
  slug: hagglebee-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-accounts-api-openapi.yml
- filename: hagglebee-discovery-api-openapi.yml
  format: yaml
  label: Hagglebee Discovery API
  slug: hagglebee-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-discovery-api-openapi.yml
- filename: hagglebee-posts-api-openapi.yml
  format: yaml
  label: Hagglebee Posts API
  slug: hagglebee-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-posts-api-openapi.yml
- filename: hagglebee-webhooks-api-openapi.yml
  format: yaml
  label: Hagglebee Webhooks API
  slug: hagglebee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-webhooks-api-openapi.yml
- filename: hagglebee-oauth-api-openapi.yml
  format: yaml
  label: Hagglebee OAuth API
  slug: hagglebee-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-oauth-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: 'Deprecations are marked deprecated: true in openapi.yml and announced in the changelog.'
  breaking_change_definition:
    text: Additions — new fields, new optional parameters, new operations, new error codes — are not breaking
  headers:
    deprecation: true
    sunset: true
    text: Responses from a deprecated operation carry a Deprecation header (RFC 9745) with the date it was deprecated, and a Sunset header (RFC 8594) with the date it will stop working
  minimum_notice:
    period: 14 days
    text: we announce a breaking change in the changelog at least 14 days before it ships, where possible
  support_window:
    period: 6 months
    text: A deprecated operation or field keeps working for at least 6 months after its deprecation is announced.
  versioning_scheme:
    text: A breaking change goes into a new version ( v2 ); v1 keeps running alongside it for the same 6 months at least.
    value: major version in URL path (v1, v2)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Hagglebee
provenance_date: '2026-11-09'
provider_name: Hagglebee
provider_slug: hagglebee
slug: hagglebee-deprecation-policy
source_date: '2026-11-09'
source_filename: hagglebee-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://hagglebee.com/lifecycle/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Hagglebee\naid: hagglebee\nurl: https://hagglebee.com/lifecycle/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 14 days\n  text: we announce a breaking change in the changelog at least 14 days before it ships, where possible\nsupport_window:\n  period: 6 months\n  text: A deprecated operation or field keeps working for at least 6 months after its deprecation is announced.\nannouncement_channels:\n- channel: changelog\n  text: 'Deprecations are marked deprecated: true in openapi.yml and announced in the changelog.'\nheaders:\n  deprecation: true\n  sunset: true\n  text: Responses from a deprecated\
  \ operation carry a Deprecation header (RFC 9745) with the date it was deprecated,\n    and a Sunset header (RFC 8594) with the date it will stop working\nversioning_scheme:\n  value: major version in URL path (v1, v2)\n  text: A breaking change goes into a new version ( v2 ); v1 keeps running alongside it for the same 6 months at\n    least.\nbreaking_change_definition:\n  text: Additions — new fields, new optional parameters, new operations, new error codes — are not breaking\n"
source_yaml_url: https://artifacts.apis.io/hagglebee/deprecation/hagglebee-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Hagglebee's own page on 2026-11-09.
synthetic: false
tags:
- Agents
- MCP
- Classifieds
- Marketplace
- Content Moderation
- Publishing
---
