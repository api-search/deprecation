---
api_specs:
- filename: cisco-messages-api-openapi.yml
  format: yaml
  label: Cisco Messages API
  slug: cisco-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco/openapi/cisco-messages-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: other
    text: Mark the deprecated operation or version as deprecated in the OAS.
  breaking_change_definition:
    text: Sunsetting is a breaking change.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: An operation or version is sunset after the deprecation period has elapsed.
  versioning_scheme:
    text: At Meraki, we use simple integers for versions, for example, "v1".
    value: major versions as integers, revisions named like 1.50.0
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Cisco
provenance_date: '2026-11-09'
provider_name: Cisco
provider_slug: cisco
slug: cisco-deprecation-policy
source_date: '2026-11-09'
source_filename: cisco-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developer.cisco.com/meraki/api-v1/deprecation/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Cisco\naid: cisco\nurl: https://developer.cisco.com/meraki/api-v1/deprecation/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: An operation or version is sunset after the deprecation period has elapsed.\nannouncement_channels:\n- channel: other\n  text: Mark the deprecated operation or version as deprecated in the OAS.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: major versions as integers, revisions named like 1.50.0\n  text: At Meraki, we use simple integers for versions, for example, \"\
  v1\".\nbreaking_change_definition:\n  text: Sunsetting is a breaking change.\n"
source_yaml_url: https://artifacts.apis.io/cisco/deprecation/cisco-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from Cisco's own page on 2026-11-09.
synthetic: false
tags:
- Fortune 100
- Collaboration
- Enterprise
- Networking
- Security
- SD-WAN
---
