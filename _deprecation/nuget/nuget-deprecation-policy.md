---
api_specs:
- filename: nuget-package-publish-api-openapi.yml
  format: yaml
  label: NuGet Package Publish API
  slug: nuget-package-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-package-publish-api-openapi.yml
- filename: nuget-registration-api-openapi.yml
  format: yaml
  label: NuGet Registration API
  slug: nuget-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-registration-api-openapi.yml
- filename: nuget-service-index-api-openapi.yml
  format: yaml
  label: NuGet Service Index API
  slug: nuget-service-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-service-index-api-openapi.yml
- filename: nuget-autocomplete-api-openapi.yml
  format: yaml
  label: Microsoft NuGet Autocomplete API
  slug: microsoft-nuget-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-autocomplete-api-openapi.yml
- filename: nuget-flatcontainer-api-openapi.yml
  format: yaml
  label: Microsoft NuGet Flatcontainer API
  slug: microsoft-nuget-flatcontainer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-flatcontainer-api-openapi.yml
- filename: nuget-query-api-openapi.yml
  format: yaml
  label: Microsoft NuGet Query API
  slug: microsoft-nuget-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-query-api-openapi.yml
- filename: nuget-registration5-gz-semver2-api-openapi.yml
  format: yaml
  label: Microsoft NuGet Registration5 Gz Semver2 API
  slug: microsoft-nuget-registration5-gz-semver2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-registration5-gz-semver2-api-openapi.yml
claim_count: 1
description: ''
doc:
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
    period: null
    text: null
  versioning_scheme:
    text: As non-breaking changes are made to the service index schema, the version string's minor version will be increased.
    value: major.minor
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: NuGet
provenance_date: '2026-11-10'
provider_name: NuGet
provider_slug: nuget
slug: nuget-deprecation-policy
source_date: '2026-11-10'
source_filename: nuget-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://learn.microsoft.com/en-us/nuget/api/overview
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: NuGet\naid: nuget\nurl: https://learn.microsoft.com/en-us/nuget/api/overview\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: major.minor\n  text: As non-breaking changes are made to the service index schema, the version string's minor version will be\n    increased.\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/nuget/deprecation/nuget-deprecation-policy.yml
stated_fields:
- versioning_scheme
summary_line: 1 quoted statement, read from NuGet's own page on 2026-11-10.
synthetic: false
tags:
- Package Management
- .NET
- Packages
- Dependencies
- Software Distribution
- Registry
- Developer Tools
---
