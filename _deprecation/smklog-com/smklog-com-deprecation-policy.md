---
api_specs:
- filename: smklog-com-operations-api-openapi.yml
  format: yaml
  label: SMKlog Operations API
  slug: smklog-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-operations-api-openapi.yml
- filename: smklog-com-dimensional-weight-api-openapi.yml
  format: yaml
  label: SMKlog Dimensional Weight API
  slug: smklog-com-dimensional-weight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-dimensional-weight-api-openapi.yml
- filename: smklog-com-holiday-shipping-api-openapi.yml
  format: yaml
  label: SMKlog Holiday Shipping API
  slug: smklog-com-holiday-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-holiday-shipping-api-openapi.yml
- filename: smklog-com-payments-api-openapi.yml
  format: yaml
  label: SMKlog Payments API
  slug: smklog-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-payments-api-openapi.yml
- filename: smklog-com-price-index-api-openapi.yml
  format: yaml
  label: SMKlog Price Index API
  slug: smklog-com-price-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-price-index-api-openapi.yml
- filename: smklog-com-refunds-api-openapi.yml
  format: yaml
  label: SMKlog Refunds API
  slug: smklog-com-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-refunds-api-openapi.yml
- filename: smklog-com-shipping-rates-api-openapi.yml
  format: yaml
  label: SMKlog Shipping Rates API
  slug: smklog-com-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-shipping-rates-api-openapi.yml
- filename: smklog-com-shipping-restrictions-api-openapi.yml
  format: yaml
  label: SMKlog Shipping Restrictions API
  slug: smklog-com-shipping-restrictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-shipping-restrictions-api-openapi.yml
- filename: smklog-com-tracking-api-openapi.yml
  format: yaml
  label: SMKlog Tracking API
  slug: smklog-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-tracking-api-openapi.yml
- filename: smklog-com-webhooks-api-openapi.yml
  format: yaml
  label: SMKlog Webhooks API
  slug: smklog-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smklog-com/openapi/smklog-com-webhooks-api-openapi.yml
claim_count: 8
description: ''
doc:
  announcement_channels:
  - channel: other
    text: a dated entry on the news page
  - channel: other
    text: a note in the field or operation description in the OpenAPI contract
  - channel: header
    text: the Deprecation and Sunset response headers (RFC 9745 and RFC 8594) on every answer that touches the deprecated part
  breaking_change_definition:
    text: Changes that only add something (a new field, a new example, a new optional parameter) are not deprecations and need no notice
  headers:
    deprecation: true
    sunset: true
    text: the Deprecation and Sunset response headers (RFC 9745 and RFC 8594)
  minimum_notice:
    period: 90 days
    text: is announced at least 90 days before it stops working
  support_window:
    period: 12 months
    text: The current major version, 1.x, is supported for at least 12 months after a 2.0 is published
  versioning_scheme:
    text: the API carries one product version (today 1.5.0, shared by the MCP server card, the agent card and GET /status)
    value: single product version plus separate OpenAPI contract version
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: SMKlog
provenance_date: '2026-11-10'
provider_name: SMKlog
provider_slug: smklog-com
slug: smklog-com-deprecation-policy
source_date: '2026-11-10'
source_filename: smklog-com-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://smklog.com/trust/commitments#deprecation
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: SMKlog\naid: smklog-com\nurl: https://smklog.com/trust/commitments#deprecation\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 90 days\n  text: is announced at least 90 days before it stops working\nsupport_window:\n  period: 12 months\n  text: The current major version, 1.x, is supported for at least 12 months after a 2.0 is published\nannouncement_channels:\n- channel: other\n  text: a dated entry on the news page\n- channel: other\n  text: a note in the field or operation description in the OpenAPI contract\n- channel: header\n  text: the Deprecation and Sunset response headers (RFC 9745 and\
  \ RFC 8594) on every answer that touches the deprecated\n    part\nheaders:\n  deprecation: true\n  sunset: true\n  text: the Deprecation and Sunset response headers (RFC 9745 and RFC 8594)\nversioning_scheme:\n  value: single product version plus separate OpenAPI contract version\n  text: the API carries one product version (today 1.5.0, shared by the MCP server card, the agent card and GET\n    /status)\nbreaking_change_definition:\n  text: Changes that only add something (a new field, a new example, a new optional parameter) are not deprecations\n    and need no notice\n"
source_yaml_url: https://artifacts.apis.io/smklog-com/deprecation/smklog-com-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 8 quoted statements, read from SMKlog's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Shipping
- Logistics
- Parcel Shipping
- shipping-rates
- Shipping Labels
- E-Commerce
- Agents
- MCP
- A2A
---
