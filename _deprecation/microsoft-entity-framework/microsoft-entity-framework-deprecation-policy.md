---
claim_count: 3
description: ''
doc:
  breaking_change_definition:
    text: Major version updates (for example, from EF Core 9 to EF Core 10) often have breaking changes.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: Entity Framework Core releases and support are aligned with .NET releases and support.
  versioning_scheme:
    text: For example, for EF Core 10.0, use 10.0.x for the highest 'x' available.
    value: major.minor.patch
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Microsoft Entity Framework
provenance_date: '2026-11-10'
provider_name: Microsoft Entity Framework
provider_slug: microsoft-entity-framework
slug: microsoft-entity-framework-deprecation-policy
source_date: '2026-11-10'
source_filename: microsoft-entity-framework-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://learn.microsoft.com/en-us/ef/core/what-is-new/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Microsoft Entity Framework\naid: microsoft-entity-framework\nurl: https://learn.microsoft.com/en-us/ef/core/what-is-new/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: Entity Framework Core releases and support are aligned with .NET releases and support.\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: major.minor.patch\n  text: For example, for EF Core 10.0, use 10.0.x for the highest 'x' available.\nbreaking_change_definition:\n  text: Major version updates (for example,\
  \ from EF Core 9 to EF Core 10) often have breaking changes.\n"
source_yaml_url: https://artifacts.apis.io/microsoft-entity-framework/deprecation/microsoft-entity-framework-deprecation-policy.yml
stated_fields:
- support_window
- versioning_scheme
- breaking_change_definition
summary_line: 3 quoted statements, read from Microsoft Entity Framework's own page on 2026-11-10.
synthetic: false
tags:
- .NET
- Data Access
- Database
- Entity Framework
- ORM
---
