---
api_specs:
- filename: microsoft-office-drive-api-openapi.yml
  format: yaml
  label: Microsoft Office Drive API
  slug: microsoft-office-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-office/openapi/microsoft-office-drive-api-openapi.yml
- filename: microsoft-office-mail-api-openapi.yml
  format: yaml
  label: Microsoft Office Mail API
  slug: microsoft-office-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-office/openapi/microsoft-office-mail-api-openapi.yml
- filename: microsoft-office-teams-api-openapi.yml
  format: yaml
  label: Microsoft Office Teams API
  slug: microsoft-office-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-office/openapi/microsoft-office-teams-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: These changes are listed in the Microsoft Graph changelog.
  breaking_change_definition:
    text: Changes to the URL or fundamental request/response associated with a resource
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 24 months
    text: Microsoft declares a version as deprecated at least 24 months in advance of retiring it.
  support_window:
    period: 24 months
    text: we'll no longer support it 24 months after the announcement.
  versioning_scheme:
    text: When we increment the major version of the API (for example, from v1.0 to v2.0)
    value: major version number increments (e.g. v1.0 to v2.0)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Microsoft Office
provenance_date: '2026-11-10'
provider_name: Microsoft Office
provider_slug: microsoft-office
slug: microsoft-office-deprecation-policy
source_date: '2026-11-10'
source_filename: microsoft-office-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://learn.microsoft.com/en-us/graph/versioning-and-support#deprecation
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Microsoft Office\naid: microsoft-office\nurl: https://learn.microsoft.com/en-us/graph/versioning-and-support#deprecation\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 24 months\n  text: Microsoft declares a version as deprecated at least 24 months in advance of retiring it.\nsupport_window:\n  period: 24 months\n  text: we'll no longer support it 24 months after the announcement.\nannouncement_channels:\n- channel: changelog\n  text: These changes are listed in the Microsoft Graph changelog.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: major version\
  \ number increments (e.g. v1.0 to v2.0)\n  text: When we increment the major version of the API (for example, from v1.0 to v2.0)\nbreaking_change_definition:\n  text: Changes to the URL or fundamental request/response associated with a resource\n"
source_yaml_url: https://artifacts.apis.io/microsoft-office/deprecation/microsoft-office-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from Microsoft Office's own page on 2026-11-10.
synthetic: false
tags:
- Collaboration
- Documents
- Microsoft
- Office
- Productivity
- Microsoft Office
---
