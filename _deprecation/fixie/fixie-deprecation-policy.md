---
api_specs:
- filename: fixie-accounts-api-openapi.yml
  format: yaml
  label: Fixie Accounts API
  slug: fixie-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-accounts-api-openapi.yml
- filename: fixie-agents-api-openapi.yml
  format: yaml
  label: Fixie Agents API
  slug: fixie-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-agents-api-openapi.yml
- filename: fixie-api-keys-api-openapi.yml
  format: yaml
  label: Fixie API Keys API
  slug: fixie-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-api-keys-api-openapi.yml
- filename: fixie-call-throttles-api-openapi.yml
  format: yaml
  label: Fixie Call Throttles API
  slug: fixie-call-throttles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-call-throttles-api-openapi.yml
- filename: fixie-calls-api-openapi.yml
  format: yaml
  label: Fixie Calls API
  slug: fixie-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-calls-api-openapi.yml
- filename: fixie-corpora-api-openapi.yml
  format: yaml
  label: Fixie Corpora API
  slug: fixie-corpora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-corpora-api-openapi.yml
- filename: fixie-deleted-calls-api-openapi.yml
  format: yaml
  label: Fixie Deleted Calls API
  slug: fixie-deleted-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-deleted-calls-api-openapi.yml
- filename: fixie-models-api-openapi.yml
  format: yaml
  label: Fixie Models API
  slug: fixie-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-models-api-openapi.yml
- filename: fixie-schema-api-openapi.yml
  format: yaml
  label: Fixie Schema API
  slug: fixie-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-schema-api-openapi.yml
- filename: fixie-sip-api-openapi.yml
  format: yaml
  label: Fixie Sip API
  slug: fixie-sip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-sip-api-openapi.yml
- filename: fixie-telephony-configs-api-openapi.yml
  format: yaml
  label: Fixie Telephony Configs API
  slug: fixie-telephony-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-telephony-configs-api-openapi.yml
- filename: fixie-tools-api-openapi.yml
  format: yaml
  label: Fixie Tools API
  slug: fixie-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-tools-api-openapi.yml
- filename: fixie-voices-api-openapi.yml
  format: yaml
  label: Fixie Voices API
  slug: fixie-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-voices-api-openapi.yml
- filename: fixie-webhooks-api-openapi.yml
  format: yaml
  label: Fixie Webhooks API
  slug: fixie-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-webhooks-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Reminders in changelog and community updates
  - channel: other
    text: Direct communications to affected users
  breaking_change_definition:
    text: null
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 30-day
    text: 'Pre-release features: 30-day minimum deprecation period'
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: the Ultravox APIs have not yet reached v1
    value: pre-v1
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Fixie
provenance_date: '2026-11-09'
provider_name: Fixie
provider_slug: fixie
slug: fixie-deprecation-policy
source_date: '2026-11-09'
source_filename: fixie-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.ultravox.ai/changelog/deprecation
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Fixie\naid: fixie\nurl: https://docs.ultravox.ai/changelog/deprecation\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 30-day\n  text: 'Pre-release features: 30-day minimum deprecation period'\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: Reminders in changelog and community updates\n- channel: other\n  text: Direct communications to affected users\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: pre-v1\n  text: the Ultravox APIs have not yet reached v1\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/fixie/deprecation/fixie-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- versioning_scheme
summary_line: 4 quoted statements, read from Fixie's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Voice AI
- Conversational AI
- Real-Time
- Speech
- Agents
- Telephony
- Machine Learning
- SIP
- Webhook
---
