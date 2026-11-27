---
claim_count: 7
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: It is announced in the API changelog with the date it stops working.
  - channel: header
    text: 'From that day, every response from it carries: Header Standard Example Deprecation RFC 9745'
  breaking_change_definition:
    text: 'Breaking (only in a new dated version): removing or renaming an endpoint, a field, a query parameter or an enum value; changing a field’s type, format, units or meaning'
  headers:
    deprecation: true
    sunset: true
    text: 'Deprecation: @1790812800 (when it was deprecated, Unix seconds) Sunset RFC 8594 Sunset: Sat, 01 May 2027 00:00:00 GMT (when it stops working)'
  minimum_notice:
    period: at least six months
    text: nothing is removed without at least six months of notice, in headers and in the API changelog
  support_window:
    period: at least six months
    text: A version stays supported for at least six months after the next version is published, and in practice until usage has moved.
  versioning_scheme:
    text: 'Versions are dates: YYYY-MM-DD . The current and only version is 2026-09-25 .'
    value: dated versions YYYY-MM-DD
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Tickwire
provenance_date: '2026-11-10'
provider_name: Tickwire
provider_slug: tickwire-io
slug: tickwire-io-deprecation-policy
source_date: '2026-11-10'
source_filename: tickwire-io-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://tickwire.io/docs/versioning/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Tickwire\naid: tickwire-io\nurl: https://tickwire.io/docs/versioning/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: at least six months\n  text: nothing is removed without at least six months of notice, in headers and in the API changelog\nsupport_window:\n  period: at least six months\n  text: A version stays supported for at least six months after the next version is published, and in practice until\n    usage has moved.\nannouncement_channels:\n- channel: changelog\n  text: It is announced in the API changelog with the date it stops working.\n- channel: header\n  text: 'From that day, every\
  \ response from it carries: Header Standard Example Deprecation RFC 9745'\nheaders:\n  deprecation: true\n  sunset: true\n  text: 'Deprecation: @1790812800 (when it was deprecated, Unix seconds) Sunset RFC 8594 Sunset: Sat, 01 May 2027\n    00:00:00 GMT (when it stops working)'\nversioning_scheme:\n  value: dated versions YYYY-MM-DD\n  text: 'Versions are dates: YYYY-MM-DD . The current and only version is 2026-09-25 .'\nbreaking_change_definition:\n  text: 'Breaking (only in a new dated version): removing or renaming an endpoint, a field, a query parameter or\n    an enum value; changing a field’s type, format, units or meaning'\n"
source_yaml_url: https://artifacts.apis.io/tickwire-io/deprecation/tickwire-io-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 7 quoted statements, read from Tickwire's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- Trading
- MetaTrader
---
