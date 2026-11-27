---
api_specs:
- filename: github-actions-oidc-api-openapi.yml
  format: yaml
  label: GitHub Actions OIDC API
  slug: github-actions-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-actions/openapi/github-actions-oidc-api-openapi.yml
- filename: github-actions-actions-api-openapi.yml
  format: yaml
  label: GitHub Actions Actions API
  slug: github-actions-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-actions/openapi/github-actions-actions-api-openapi.yml
- filename: github-actions-merge-queue-api-openapi.yml
  format: yaml
  label: GitHub Actions Merge Queue API
  slug: github-actions-merge-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/github-actions/openapi/github-actions-merge-queue-api-openapi.yml
claim_count: 7
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Before upgrading to a new REST API version, you should read the changelog of breaking changes for the new API version
  - channel: other
    text: GitHub will communicate such changes through release notes, changelogs, and direct communication explaining what changed and why.
  breaking_change_definition:
    text: Breaking changes are changes that can potentially break an integration.
  headers:
    deprecation: true
    sunset: true
    text: 'GitHub includes the following headers in API responses to help you prepare for migration: Deprecation — The date when the API version will be closing down'
  minimum_notice:
    period: null
    text: We will provide advance notice before releasing breaking changes.
  support_window:
    period: 24 months
    text: API versions are supported for 24 months after a newer API version is released.
  versioning_scheme:
    text: The API version name is based on the date when the API version was released.
    value: date-based
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: GitHub Actions
provenance_date: '2026-11-09'
provider_name: GitHub Actions
provider_slug: github-actions
slug: github-actions-deprecation-policy
source_date: '2026-11-09'
source_filename: github-actions-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.github.com/en/rest/about-the-rest-api/api-versions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: GitHub Actions\naid: github-actions\nurl: https://docs.github.com/en/rest/about-the-rest-api/api-versions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: We will provide advance notice before releasing breaking changes.\nsupport_window:\n  period: 24 months\n  text: API versions are supported for 24 months after a newer API version is released.\nannouncement_channels:\n- channel: changelog\n  text: Before upgrading to a new REST API version, you should read the changelog of breaking changes for the new\n    API version\n- channel: other\n  text: GitHub will communicate such changes\
  \ through release notes, changelogs, and direct communication explaining\n    what changed and why.\nheaders:\n  deprecation: true\n  sunset: true\n  text: 'GitHub includes the following headers in API responses to help you prepare for migration: Deprecation —\n    The date when the API version will be closing down'\nversioning_scheme:\n  value: date-based\n  text: The API version name is based on the date when the API version was released.\nbreaking_change_definition:\n  text: Breaking changes are changes that can potentially break an integration.\n"
source_yaml_url: https://artifacts.apis.io/github-actions/deprecation/github-actions-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 7 quoted statements, read from GitHub Actions's own page on 2026-11-09.
synthetic: false
tags:
- CI/CD
- Continuous Integration
- Continuous Deployment
- DevOps
- Pipelines
- Workflows
- Automation
- Developer Tools
- Software Development
- Build Automation
- T1
- GitHub
---
