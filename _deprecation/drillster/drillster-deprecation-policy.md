---
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: header
    text: Deprecation – The API version in question will be marked as deprecated in the documentation.
  - channel: other
    text: Customer communication – A timeline will be set for decommissioning of the older API version.
  breaking_change_definition:
    text: Changes that cannot be made in a backward-compatible way will be implemented in a new version of the API.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: let developers know in advance if there are planned changes that may break existing integrations
  support_window:
    period: null
    text: Each documented version of the Drillster REST API is guaranteed to remain compatible for the lifespan of that version.
  versioning_scheme:
    text: Changes that cannot be made in a backward-compatible way will be implemented in a new version of the API.
    value: numbered API versions (e.g. 2.1.1)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Drillster
provenance_date: '2026-11-09'
provider_name: Drillster
provider_slug: drillster
slug: drillster-deprecation-policy
source_date: '2026-11-09'
source_filename: drillster-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://www.drillster.com/info/developers/api/2.1.1/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Drillster\naid: drillster\nurl: https://www.drillster.com/info/developers/api/2.1.1/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: let developers know in advance if there are planned changes that may break existing integrations\nsupport_window:\n  period: null\n  text: Each documented version of the Drillster REST API is guaranteed to remain compatible for the lifespan of\n    that version.\nannouncement_channels:\n- channel: header\n  text: Deprecation – The API version in question will be marked as deprecated in the documentation.\n- channel: other\n  text: Customer communication\
  \ – A timeline will be set for decommissioning of the older API version.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: numbered API versions (e.g. 2.1.1)\n  text: Changes that cannot be made in a backward-compatible way will be implemented in a new version of the API.\nbreaking_change_definition:\n  text: Changes that cannot be made in a backward-compatible way will be implemented in a new version of the API.\n"
source_yaml_url: https://artifacts.apis.io/drillster/deprecation/drillster-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Drillster's own page on 2026-11-09.
synthetic: false
tags:
- Assessment
- Education
- Learning
- Quizzes
- Training
- LMS
- Adaptive Learning
- Compliance Training
- Webhook
---
