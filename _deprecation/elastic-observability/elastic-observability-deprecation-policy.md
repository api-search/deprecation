---
api_specs:
- filename: elastic-observability-server-info-api-openapi.yml
  format: yaml
  label: Elastic Observability Server Info API
  slug: elastic-observability-server-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-observability/openapi/elastic-observability-server-info-api-openapi.yml
- filename: elastic-observability-agent-config-api-openapi.yml
  format: yaml
  label: Elastic Observability agent config API
  slug: elastic-observability-agent-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-observability/openapi/elastic-observability-agent-config-api-openapi.yml
- filename: elastic-observability-event-intake-api-openapi.yml
  format: yaml
  label: Elastic Observability event intake API
  slug: elastic-observability-event-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-observability/openapi/elastic-observability-event-intake-api-openapi.yml
- filename: elastic-observability-opentelemetry-intake-api-openapi.yml
  format: yaml
  label: Elastic Observability opentelemetry intake API
  slug: elastic-observability-opentelemetry-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-observability/openapi/elastic-observability-opentelemetry-intake-api-openapi.yml
claim_count: 3
description: ''
doc:
  announcement_channels:
  - channel: other
    text: You can subscribe to the RSS feed to receive information on such Software Product Retirement Notices.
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
    period: 30 months
    text: 'Elastic will provide Maintenance to each Major Release for the longer of: 30 months from its general availability'
  versioning_scheme:
    text: Elastic uses version codes with three numbers
    value: major.minor.maintenance
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Elastic Observability
provenance_date: '2026-11-09'
provider_name: Elastic Observability
provider_slug: elastic-observability
slug: elastic-observability-deprecation-policy
source_date: '2026-11-09'
source_filename: elastic-observability-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://www.elastic.co/support/eol
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Elastic Observability\naid: elastic-observability\nurl: https://www.elastic.co/support/eol\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: 30 months\n  text: 'Elastic will provide Maintenance to each Major Release for the longer of: 30 months from its general availability'\nannouncement_channels:\n- channel: other\n  text: You can subscribe to the RSS feed to receive information on such Software Product Retirement Notices.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: major.minor.maintenance\n  text: Elastic\
  \ uses version codes with three numbers\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/elastic-observability/deprecation/elastic-observability-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
summary_line: 3 quoted statements, read from Elastic Observability's own page on 2026-11-09.
synthetic: false
tags:
- AIOps
- Observability
- APM
- Logging
- Metrics
- Tracing
- OpenTelemetry
- Monitoring
- Telemetry
---
