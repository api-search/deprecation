---
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: other
    text: If your user account is enabled for the API, you will receive breaking change communications automatically.
  breaking_change_definition:
    text: 'The following types of changes qualify as breaking changes:'
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: we will notify API users of these changes and how to correctly reach each version during the breaking changes period
  support_window:
    period: 60 days
    text: we will support two versions of the API in production, one with and one without the breaking change, for 60 days.
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: AppNexus
provenance_date: '2026-11-09'
provider_name: AppNexus
provider_slug: appnexus
slug: appnexus-deprecation-policy
source_date: '2026-11-09'
source_filename: appnexus-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://learn.microsoft.com/en-us/xandr/digital-platform-api/breaking-changes
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: AppNexus\naid: appnexus\nurl: https://learn.microsoft.com/en-us/xandr/digital-platform-api/breaking-changes\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: we will notify API users of these changes and how to correctly reach each version during the breaking changes\n    period\nsupport_window:\n  period: 60 days\n  text: we will support two versions of the API in production, one with and one without the breaking change, for\n    60 days.\nannouncement_channels:\n- channel: other\n  text: If your user account is enabled for the API, you will receive breaking change communications automatically.\n\
  headers:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: 'The following types of changes qualify as breaking changes:'\n"
source_yaml_url: https://artifacts.apis.io/appnexus/deprecation/appnexus-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- breaking_change_definition
summary_line: 4 quoted statements, read from AppNexus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AdTech
- Advertising
- Programmatic
- Ad Exchange
- DSP
- Supply Side Platform
- Mobile SDK
- Marketing
---
