---
claim_count: 2
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: ⚠️ The method member has been deprecated in the API.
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
    period: until further notice
    text: Deprecated means that going forward, method will still work for existing integrations until further notice, but its use should be replaced by channel in existing integrations.
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Nevis
provenance_date: '2026-11-10'
provider_name: Nevis
provider_slug: nevis
slug: nevis-deprecation-policy
source_date: '2026-11-10'
source_filename: nevis-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.nevis.net/authcloud/changelog
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Nevis\naid: nevis\nurl: https://docs.nevis.net/authcloud/changelog\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: until further notice\n  text: Deprecated means that going forward, method will still work for existing integrations until further notice,\n    but its use should be replaced by channel in existing integrations.\nannouncement_channels:\n- channel: changelog\n  text: ⚠️ The method member has been deprecated in the API.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n\
  \  text: null\n"
source_yaml_url: https://artifacts.apis.io/nevis/deprecation/nevis-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
summary_line: 2 quoted statements, read from Nevis's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Authentication
- Identity
- Passwordless
- FIDO2
- Passkeys
- CIAM
- Transaction Signing
- Security
---
