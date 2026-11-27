---
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Breaking changes and deprecations are announced here before they take effect.
  breaking_change_definition:
    text: null
  headers:
    deprecation: true
    sunset: true
    text: requests using them receive Deprecation and Sunset response headers indicating when support ends.
  minimum_notice:
    period: null
    text: Breaking changes and deprecations are announced here before they take effect.
  support_window:
    period: null
    text: Deprecated fields and endpoints keep working through the sunset date announced in the Deprecation and Sunset response headers
  versioning_scheme:
    text: Pin your model versions ( tzafon.northstar-cua-fast-1.6 , not an unversioned alias) and SDK versions in production
    value: pinned model and SDK versions
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Tzafon
provenance_date: '2026-11-10'
provider_name: Tzafon
provider_slug: tzafon
slug: tzafon-deprecation-policy
source_date: '2026-11-10'
source_filename: tzafon-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.lightcone.ai/guides/changelog
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Tzafon\naid: tzafon\nurl: https://docs.lightcone.ai/guides/changelog\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: Breaking changes and deprecations are announced here before they take effect.\nsupport_window:\n  period: null\n  text: Deprecated fields and endpoints keep working through the sunset date announced in the Deprecation and Sunset\n    response headers\nannouncement_channels:\n- channel: changelog\n  text: Breaking changes and deprecations are announced here before they take effect.\nheaders:\n  deprecation: true\n  sunset: true\n  text: requests using them receive Deprecation\
  \ and Sunset response headers indicating when support ends.\nversioning_scheme:\n  value: pinned model and SDK versions\n  text: Pin your model versions ( tzafon.northstar-cua-fast-1.6 , not an unversioned alias) and SDK versions in\n    production\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/tzafon/deprecation/tzafon-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
summary_line: 5 quoted statements, read from Tzafon's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Computer Use Agents
- Browser Automation
- AI Agents
- Vision Language Models
- Cloud Computers
- Automation
---
