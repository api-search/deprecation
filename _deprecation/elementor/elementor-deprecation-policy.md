---
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: blog
    text: Developers are informed of the code change in the developers blog
  - channel: other
    text: These deprecations are announced over various channels.
  breaking_change_definition:
    text: At this point, using code that is no longer exist will throw fatal PHP errors causing sites to break.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: at least 8 major versions
    text: deprecated code is only removed after at least 8 major versions
  versioning_scheme:
    text: deprecated code is only removed after at least 8 major versions
    value: major versions
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Elementor
provenance_date: '2026-11-09'
provider_name: Elementor
provider_slug: elementor
slug: elementor-deprecation-policy
source_date: '2026-11-09'
source_filename: elementor-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developers.elementor.com/docs/deprecations/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Elementor\naid: elementor\nurl: https://developers.elementor.com/docs/deprecations/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: at least 8 major versions\n  text: deprecated code is only removed after at least 8 major versions\nannouncement_channels:\n- channel: blog\n  text: Developers are informed of the code change in the developers blog\n- channel: other\n  text: These deprecations are announced over various channels.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: major versions\n  text: deprecated\
  \ code is only removed after at least 8 major versions\nbreaking_change_definition:\n  text: At this point, using code that is no longer exist will throw fatal PHP errors causing sites to break.\n"
source_yaml_url: https://artifacts.apis.io/elementor/deprecation/elementor-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from Elementor's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Website Builder
- WordPress
- Page Builder
- No-Code
- Web Design
- CMS
- Developer Tools
- Widgets
- Extensibility
---
