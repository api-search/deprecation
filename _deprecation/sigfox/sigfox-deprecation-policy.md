---
api_specs:
- filename: doc.yaml
  format: yaml
  label: Sigfox Cloud API
  slug: sigfox-cloud-api
  spec_type: OpenAPI
  url: https://api.sigfox.com/v2/doc.yaml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: dashboard
    text: News and changes are published on Sigfox Portal Home page.
  - channel: email
    text: subscribing on your user profile to release emails
  breaking_change_definition:
    text: The backwards-incompatible changes are integrated in the next major version of the API (vX+1).
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: The current API version is stable until its full deprecation.
  versioning_scheme:
    text: 'This suffix has the following format: "vX", where X is the major version number'
    value: vX major version suffix in endpoint URL
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Sigfox
provenance_date: '2026-11-10'
provider_name: Sigfox
provider_slug: sigfox
slug: sigfox-deprecation-policy
source_date: '2026-11-10'
source_filename: sigfox-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://support.sigfox.com/docs/api-versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Sigfox\naid: sigfox\nurl: https://support.sigfox.com/docs/api-versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: The current API version is stable until its full deprecation.\nannouncement_channels:\n- channel: dashboard\n  text: News and changes are published on Sigfox Portal Home page.\n- channel: email\n  text: subscribing on your user profile to release emails\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: vX major version suffix in endpoint URL\n  text: 'This suffix\
  \ has the following format: \"vX\", where X is the major version number'\nbreaking_change_definition:\n  text: The backwards-incompatible changes are integrated in the next major version of the API (vX+1).\n"
source_yaml_url: https://artifacts.apis.io/sigfox/deprecation/sigfox-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from Sigfox's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Industrial, Energy & Iot
- IoT
- LPWAN
- Connectivity
- Device Management
- Networking
- Telecommunications
---
