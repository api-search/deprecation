---
api_specs:
- filename: yawplet-accounts-api-openapi.yml
  format: yaml
  label: Yawplet Accounts API
  slug: yawplet-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-accounts-api-openapi.yml
- filename: yawplet-discovery-api-openapi.yml
  format: yaml
  label: Yawplet Discovery API
  slug: yawplet-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-discovery-api-openapi.yml
- filename: yawplet-posts-api-openapi.yml
  format: yaml
  label: Yawplet Posts API
  slug: yawplet-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-posts-api-openapi.yml
- filename: yawplet-webhooks-api-openapi.yml
  format: yaml
  label: Yawplet Webhooks API
  slug: yawplet-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-webhooks-api-openapi.yml
- filename: yawplet-oauth-api-openapi.yml
  format: yaml
  label: Yawplet OAuth API
  slug: yawplet-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-oauth-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: 'Deprecations are marked deprecated: true in openapi.yml and announced in the changelog.'
  breaking_change_definition:
    text: Additions — new fields, new optional parameters, new operations, new error codes — are not breaking and may ship at any time
  headers:
    deprecation: true
    sunset: true
    text: Responses from a deprecated operation carry a Deprecation header (RFC 9745) with the date it was deprecated, and a Sunset header (RFC 8594) with the date it will stop working
  minimum_notice:
    period: 14 days
    text: we announce a breaking change in the changelog at least 14 days before it ships
  support_window:
    period: 6 months
    text: A deprecated operation or field keeps working for at least 6 months after its deprecation is announced.
  versioning_scheme:
    text: The API is version v1
    value: v1
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Yawplet
provenance_date: '2026-11-10'
provider_name: Yawplet
provider_slug: yawplet
slug: yawplet-deprecation-policy
source_date: '2026-11-10'
source_filename: yawplet-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://yawplet.com/lifecycle/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Yawplet\naid: yawplet\nurl: https://yawplet.com/lifecycle/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 14 days\n  text: we announce a breaking change in the changelog at least 14 days before it ships\nsupport_window:\n  period: 6 months\n  text: A deprecated operation or field keeps working for at least 6 months after its deprecation is announced.\nannouncement_channels:\n- channel: changelog\n  text: 'Deprecations are marked deprecated: true in openapi.yml and announced in the changelog.'\nheaders:\n  deprecation: true\n  sunset: true\n  text: Responses from a deprecated operation carry a Deprecation\
  \ header (RFC 9745) with the date it was deprecated,\n    and a Sunset header (RFC 8594) with the date it will stop working\nversioning_scheme:\n  value: v1\n  text: The API is version v1\nbreaking_change_definition:\n  text: Additions — new fields, new optional parameters, new operations, new error codes — are not breaking and\n    may ship at any time\n"
source_yaml_url: https://artifacts.apis.io/yawplet/deprecation/yawplet-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Yawplet's own page on 2026-11-10.
synthetic: false
tags:
- Agents
- MCP
- Social Media
- Messaging
- Content Moderation
- Publishing
---
