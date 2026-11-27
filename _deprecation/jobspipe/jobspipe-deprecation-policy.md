---
api_specs:
- filename: jobspipe-account-api-openapi.yml
  format: yaml
  label: JobsPipe Account API
  slug: jobspipe-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-account-api-openapi.yml
- filename: jobspipe-billing-api-openapi.yml
  format: yaml
  label: JobsPipe Billing API
  slug: jobspipe-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-billing-api-openapi.yml
- filename: jobspipe-companies-api-openapi.yml
  format: yaml
  label: JobsPipe Companies API
  slug: jobspipe-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-companies-api-openapi.yml
- filename: jobspipe-jobs-api-openapi.yml
  format: yaml
  label: JobsPipe Jobs API
  slug: jobspipe-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-jobs-api-openapi.yml
- filename: jobspipe-labour-market-insights-api-openapi.yml
  format: yaml
  label: JobsPipe Labour Market Insights API
  slug: jobspipe-labour-market-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-labour-market-insights-api-openapi.yml
- filename: jobspipe-monitors-api-openapi.yml
  format: yaml
  label: JobsPipe Monitors API
  slug: jobspipe-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-monitors-api-openapi.yml
- filename: jobspipe-sandbox-api-openapi.yml
  format: yaml
  label: JobsPipe Sandbox API
  slug: jobspipe-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-sandbox-api-openapi.yml
- filename: jobspipe-stack-api-openapi.yml
  format: yaml
  label: JobsPipe Stack API
  slug: jobspipe-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-stack-api-openapi.yml
- filename: jobspipe-technologies-api-openapi.yml
  format: yaml
  label: JobsPipe Technologies API
  slug: jobspipe-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-technologies-api-openapi.yml
- filename: jobspipe-contacts-api-openapi.yml
  format: yaml
  label: JobsPipe Contacts API
  slug: jobspipe-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-contacts-api-openapi.yml
- filename: jobspipe-layoffs-api-openapi.yml
  format: yaml
  label: JobsPipe Layoffs API
  slug: jobspipe-layoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-layoffs-api-openapi.yml
- filename: jobspipe-live-api-openapi.yml
  format: yaml
  label: JobsPipe Live API
  slug: jobspipe-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobspipe/openapi/jobspipe-live-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Removing a deprecated field or endpoint, or changing what one means, is announced in the changelog at least 90 days before it happens.
  - channel: other
    text: A field or endpoint that is going away is marked DEPRECATED in the OpenAPI document and in the docs, with what to use instead, and keeps working.
  breaking_change_definition:
    text: 'Within a version, changes only add: new endpoints, new optional request fields, new response fields and new values in open lists.'
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 90 days
    text: Removing a deprecated field or endpoint, or changing what one means, is announced in the changelog at least 90 days before it happens.
  support_window:
    period: 12 months
    text: A major API version is supported for at least 12 months after the next major version is released.
  versioning_scheme:
    text: Every endpoint is under a major version in its path, today /v1.
    value: major version in URL path
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: JobsPipe
provenance_date: '2026-11-09'
provider_name: JobsPipe
provider_slug: jobspipe
slug: jobspipe-deprecation-policy
source_date: '2026-11-09'
source_filename: jobspipe-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://jobspipe.dev/trust/compliance#api-versioning-and-deprecation
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: JobsPipe\naid: jobspipe\nurl: https://jobspipe.dev/trust/compliance#api-versioning-and-deprecation\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 90 days\n  text: Removing a deprecated field or endpoint, or changing what one means, is announced in the changelog at least\n    90 days before it happens.\nsupport_window:\n  period: 12 months\n  text: A major API version is supported for at least 12 months after the next major version is released.\nannouncement_channels:\n- channel: changelog\n  text: Removing a deprecated field or endpoint, or changing what one means, is announced in the changelog\
  \ at least\n    90 days before it happens.\n- channel: other\n  text: A field or endpoint that is going away is marked DEPRECATED in the OpenAPI document and in the docs, with\n    what to use instead, and keeps working.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: major version in URL path\n  text: Every endpoint is under a major version in its path, today /v1.\nbreaking_change_definition:\n  text: 'Within a version, changes only add: new endpoints, new optional request fields, new response fields and\n    new values in open lists.'\n"
source_yaml_url: https://artifacts.apis.io/jobspipe/deprecation/jobspipe-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from JobsPipe's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Job
- Data
- Hiring
- JobsAPI
---
