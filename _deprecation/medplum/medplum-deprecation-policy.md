---
api_specs:
- filename: medplum-fhir-api-openapi.yml
  format: yaml
  label: Medplum Fhir API
  slug: medplum-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medplum/openapi/medplum-fhir-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Medplum will post a notice in the release notes
  - channel: other
    text: 'the #announcements Discord channel'
  breaking_change_definition:
    text: null
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: Possible, with advance notice where practical
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: Stable — full semver guarantees apply
    value: semver
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Medplum
provenance_date: '2026-11-10'
provider_name: Medplum
provider_slug: medplum
slug: medplum-deprecation-policy
source_date: '2026-11-10'
source_filename: medplum-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://www.medplum.com/docs/compliance/alpha-beta
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Medplum\naid: medplum\nurl: https://www.medplum.com/docs/compliance/alpha-beta\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: Possible, with advance notice where practical\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: Medplum will post a notice in the release notes\n- channel: other\n  text: 'the #announcements Discord channel'\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: semver\n  text: Stable — full semver guarantees apply\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/medplum/deprecation/medplum-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- versioning_scheme
summary_line: 4 quoted statements, read from Medplum's own page on 2026-11-10.
synthetic: false
tags:
- Healthcare
- FHIR
- Open Source
- Developer Platform
- HIPAA
- SMART on FHIR
- Clinical
- Interoperability
---
