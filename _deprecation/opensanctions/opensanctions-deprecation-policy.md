---
api_specs:
- filename: opensanctions-data-access-api-openapi.yml
  format: yaml
  label: OpenSanctions Data access API
  slug: opensanctions-data-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensanctions/openapi/opensanctions-data-access-api-openapi.yml
- filename: opensanctions-matching-api-openapi.yml
  format: yaml
  label: OpenSanctions Matching API
  slug: opensanctions-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensanctions/openapi/opensanctions-matching-api-openapi.yml
- filename: opensanctions-reconciliation-api-openapi.yml
  format: yaml
  label: OpenSanctions Reconciliation API
  slug: opensanctions-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensanctions/openapi/opensanctions-reconciliation-api-openapi.yml
- filename: opensanctions-system-information-api-openapi.yml
  format: yaml
  label: OpenSanctions System information API
  slug: opensanctions-system-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensanctions/openapi/opensanctions-system-information-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Follow the Changelog ( RSS Link ) and/or subscribe to the monthly newsletter in order to be aware of upcoming and planned changes.
  - channel: other
    text: We announce notable updates in our General channel there.
  - channel: other
    text: Technical updates to our software are also documented on our GitHub
  breaking_change_definition:
    text: null
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 3 months
    text: 3 months prior to effective date
  support_window:
    period: one year
    text: each major version of the yente software has a service life of one year
  versioning_scheme:
    text: As major semantic version change
    value: major semantic version
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: OpenSanctions
provenance_date: '2026-11-10'
provider_name: OpenSanctions
provider_slug: opensanctions
slug: opensanctions-deprecation-policy
source_date: '2026-11-10'
source_filename: opensanctions-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://www.opensanctions.org/docs/data/changes/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: OpenSanctions\naid: opensanctions\nurl: https://www.opensanctions.org/docs/data/changes/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 3 months\n  text: 3 months prior to effective date\nsupport_window:\n  period: one year\n  text: each major version of the yente software has a service life of one year\nannouncement_channels:\n- channel: changelog\n  text: Follow the Changelog ( RSS Link ) and/or subscribe to the monthly newsletter in order to be aware of upcoming\n    and planned changes.\n- channel: other\n  text: We announce notable updates in our General channel there.\n- channel: other\n\
  \  text: Technical updates to our software are also documented on our GitHub\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: major semantic version\n  text: As major semantic version change\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/opensanctions/deprecation/opensanctions-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
summary_line: 6 quoted statements, read from OpenSanctions's own page on 2026-11-10.
synthetic: false
tags:
- Sanctions Screening
- AML
- Politically Exposed Persons
- Compliance
- Financial Crime
- KYC
- Entity Resolution
- Open Data
- Risk Data
- Due Diligence
- Public APIs
- Agent-Native
---
