---
api_specs:
- filename: yoast-pages-api-openapi.yml
  format: yaml
  label: Yoast Pages API
  slug: yoast-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-pages-api-openapi.yml
- filename: yoast-posts-api-openapi.yml
  format: yaml
  label: Yoast Posts API
  slug: yoast-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-posts-api-openapi.yml
- filename: yoast-seo-head-api-openapi.yml
  format: yaml
  label: Yoast SEO Head API
  slug: yoast-seo-head-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-seo-head-api-openapi.yml
- filename: yoast-abilities-api-openapi.yml
  format: yaml
  label: Yoast SEO Abilities API
  slug: yoast-abilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-abilities-api-openapi.yml
- filename: yoast-provisioning-account-api-openapi.yml
  format: yaml
  label: Yoast Provisioning Account API
  slug: yoast-provisioning-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-provisioning-account-api-openapi.yml
- filename: yoast-provisioning-downloads-api-openapi.yml
  format: yaml
  label: Yoast Provisioning Downloads API
  slug: yoast-provisioning-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-provisioning-downloads-api-openapi.yml
- filename: yoast-provisioning-users-api-openapi.yml
  format: yaml
  label: Yoast Provisioning Users API
  slug: yoast-provisioning-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-provisioning-users-api-openapi.yml
- filename: yoast-schema-aggregator-api-openapi.yml
  format: yaml
  label: Yoast Schema Aggregator API
  slug: yoast-schema-aggregator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-schema-aggregator-api-openapi.yml
- filename: yoast-subscription-provisioning-api-openapi.yml
  format: yaml
  label: Yoast Subscription Provisioning API
  slug: yoast-subscription-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-subscription-provisioning-api-openapi.yml
claim_count: 3
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Add one only when the removal is notable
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
    period: one year
    text: Once a year, all deprecated functionality older than one year is removed.
  versioning_scheme:
    text: '@deprecated X.Y'
    value: Yoast SEO X.Y
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Yoast
provenance_date: '2026-11-10'
provider_name: Yoast
provider_slug: yoast
slug: yoast-deprecation-policy
source_date: '2026-11-10'
source_filename: yoast-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://github.com/Yoast/wordpress-seo/blob/trunk/DEPRECATING.md
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Yoast\naid: yoast\nurl: https://github.com/Yoast/wordpress-seo/blob/trunk/DEPRECATING.md\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: one year\n  text: Once a year, all deprecated functionality older than one year is removed.\nannouncement_channels:\n- channel: changelog\n  text: Add one only when the removal is notable\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: Yoast SEO X.Y\n  text: '@deprecated X.Y'\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/yoast/deprecation/yoast-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
summary_line: 3 quoted statements, read from Yoast's own page on 2026-11-10.
synthetic: false
tags:
- SEO
- WordPress
- Content Optimization
- Schema
- Metadata
- Structured Data
- Content Analysis
- Agent Readiness
- Plugins
---
