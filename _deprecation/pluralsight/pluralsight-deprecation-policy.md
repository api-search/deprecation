---
api_specs:
- filename: pluralsight-catalog-api-openapi.yml
  format: yaml
  label: Pluralsight Catalog API
  slug: pluralsight-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-catalog-api-openapi.yml
- filename: pluralsight-coding-metrics-api-openapi.yml
  format: yaml
  label: Pluralsight Coding Metrics API
  slug: pluralsight-coding-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-coding-metrics-api-openapi.yml
- filename: pluralsight-collaboration-metrics-api-openapi.yml
  format: yaml
  label: Pluralsight Collaboration Metrics API
  slug: pluralsight-collaboration-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-collaboration-metrics-api-openapi.yml
- filename: pluralsight-commits-api-openapi.yml
  format: yaml
  label: Pluralsight Commits API
  slug: pluralsight-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-commits-api-openapi.yml
- filename: pluralsight-dora-metrics-api-openapi.yml
  format: yaml
  label: Pluralsight DORA Metrics API
  slug: pluralsight-dora-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-dora-metrics-api-openapi.yml
- filename: pluralsight-integrations-api-openapi.yml
  format: yaml
  label: Pluralsight Integrations API
  slug: pluralsight-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-integrations-api-openapi.yml
- filename: pluralsight-licensing-api-openapi.yml
  format: yaml
  label: Pluralsight Licensing API
  slug: pluralsight-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-licensing-api-openapi.yml
- filename: pluralsight-pull-requests-api-openapi.yml
  format: yaml
  label: Pluralsight Pull Requests API
  slug: pluralsight-pull-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-pull-requests-api-openapi.yml
- filename: pluralsight-reports-api-openapi.yml
  format: yaml
  label: Pluralsight Reports API
  slug: pluralsight-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-reports-api-openapi.yml
- filename: pluralsight-repos-api-openapi.yml
  format: yaml
  label: Pluralsight Repos API
  slug: pluralsight-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-repos-api-openapi.yml
- filename: pluralsight-tickets-api-openapi.yml
  format: yaml
  label: Pluralsight Tickets API
  slug: pluralsight-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-tickets-api-openapi.yml
- filename: pluralsight-users-api-openapi.yml
  format: yaml
  label: Pluralsight Users API
  slug: pluralsight-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-users-api-openapi.yml
- filename: pluralsight-graph-ql-api-openapi.yml
  format: yaml
  label: Pluralsight Graph QL API
  slug: pluralsight-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluralsight/openapi/pluralsight-graph-ql-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: View the changelog, any deprecation notices should be found there.
  - channel: email
    text: We then send out an email to all plans/apikeys that have been using operations that will be deprecated within a recent time period.
  - channel: dashboard
    text: If an operation or field is deprecated, this information will be displayed on the doc page for the operation in question.
  breaking_change_definition:
    text: Alpha An operation or field marked as Alpha is subject to breaking changes with little or no warning.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 6 months
    text: '1: Notice phase - 6 months'
  support_window:
    period: 9 months
    text: After a total of 9 months, the operation will be removed.
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Pluralsight
provenance_date: '2026-11-10'
provider_name: Pluralsight
provider_slug: pluralsight
slug: pluralsight-deprecation-policy
source_date: '2026-11-10'
source_filename: pluralsight-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developer.pluralsight.com/docs/deprecations/deprecation-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Pluralsight\naid: pluralsight\nurl: https://developer.pluralsight.com/docs/deprecations/deprecation-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 6 months\n  text: '1: Notice phase - 6 months'\nsupport_window:\n  period: 9 months\n  text: After a total of 9 months, the operation will be removed.\nannouncement_channels:\n- channel: changelog\n  text: View the changelog, any deprecation notices should be found there.\n- channel: email\n  text: We then send out an email to all plans/apikeys that have been using operations that will be deprecated within\n    a recent time period.\n- channel:\
  \ dashboard\n  text: If an operation or field is deprecated, this information will be displayed on the doc page for the operation\n    in question.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: Alpha An operation or field marked as Alpha is subject to breaking changes with little or no warning.\n"
source_yaml_url: https://artifacts.apis.io/pluralsight/deprecation/pluralsight-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- breaking_change_definition
summary_line: 6 quoted statements, read from Pluralsight's own page on 2026-11-10.
synthetic: false
tags:
- Courses
- Education
- Engineering Metrics
- Learning
- Skills Assessment
- Technology
- Video Training
---
