---
api_specs:
- filename: venice-ai-api-keys-api-openapi.yml
  format: yaml
  label: Venice.ai API Keys API
  slug: venice-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-api-keys-api-openapi.yml
- filename: venice-ai-audio-api-openapi.yml
  format: yaml
  label: Venice.ai Audio API
  slug: venice-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-audio-api-openapi.yml
- filename: venice-ai-augment-api-openapi.yml
  format: yaml
  label: Venice.ai Augment API
  slug: venice-ai-augment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-augment-api-openapi.yml
- filename: venice-ai-billing-api-openapi.yml
  format: yaml
  label: Venice.ai Billing API
  slug: venice-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-billing-api-openapi.yml
- filename: venice-ai-characters-api-openapi.yml
  format: yaml
  label: Venice.ai Characters API
  slug: venice-ai-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-characters-api-openapi.yml
- filename: venice-ai-crypto-rpc-api-openapi.yml
  format: yaml
  label: Venice.ai Crypto RPC API
  slug: venice-ai-crypto-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-crypto-rpc-api-openapi.yml
- filename: venice-ai-decisions-api-openapi.yml
  format: yaml
  label: Venice.ai Decisions API
  slug: venice-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-decisions-api-openapi.yml
- filename: venice-ai-embeddings-api-openapi.yml
  format: yaml
  label: Venice.ai Embeddings API
  slug: venice-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-embeddings-api-openapi.yml
- filename: venice-ai-image-api-openapi.yml
  format: yaml
  label: Venice.ai Image API
  slug: venice-ai-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-image-api-openapi.yml
- filename: venice-ai-models-api-openapi.yml
  format: yaml
  label: Venice.ai Models API
  slug: venice-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-models-api-openapi.yml
- filename: venice-ai-preview-api-openapi.yml
  format: yaml
  label: Venice.ai Preview API
  slug: venice-ai-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-preview-api-openapi.yml
- filename: venice-ai-responses-api-openapi.yml
  format: yaml
  label: Venice.ai Responses API
  slug: venice-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-responses-api-openapi.yml
- filename: venice-ai-speech-api-openapi.yml
  format: yaml
  label: Venice.ai Speech API
  slug: venice-ai-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-speech-api-openapi.yml
- filename: venice-ai-transcriptions-api-openapi.yml
  format: yaml
  label: Venice.ai Transcriptions API
  slug: venice-ai-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-transcriptions-api-openapi.yml
- filename: venice-ai-video-api-openapi.yml
  format: yaml
  label: Venice.ai Video API
  slug: venice-ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-video-api-openapi.yml
- filename: venice-ai-voices-api-openapi.yml
  format: yaml
  label: Venice.ai Voices API
  slug: venice-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-voices-api-openapi.yml
- filename: venice-ai-x402-api-openapi.yml
  format: yaml
  label: Venice.ai X402 API
  slug: venice-ai-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-x402-api-openapi.yml
- filename: venice-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Venice.ai Chat Completions API
  slug: venice-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venice-ai/openapi/venice-ai-chat-completions-api-openapi.yml
claim_count: 7
description: ''
doc:
  announcement_channels:
  - channel: dashboard
    text: The List Models API endpoint (models with a scheduled retirement include a deprecation object)
  - channel: changelog
    text: Our changelog
  - channel: email
    text: Email notifications, sent automatically if you’ve called the model in the past 15 days
  breaking_change_definition:
    text: If there’s a breaking change, we will release a new model ID (for example, add a version like v2). If there are no breaking changes, we may update the existing model and will communicate significant changes.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 7–15 days
    text: When a model meets deprecation criteria, we provide 7–15 days’ notice before removal.
  support_window:
    period: 30 days
    text: Models remain listed for 30 days after their removal date.
  versioning_scheme:
    text: If there’s a breaking change, we will release a new model ID (for example, add a version like v2).
    value: new model ID with version suffix
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Venice.ai
provenance_date: '2026-11-10'
provider_name: Venice.ai
provider_slug: venice-ai
slug: venice-ai-deprecation-policy
source_date: '2026-11-10'
source_filename: venice-ai-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.venice.ai/overview/deprecations
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Venice.ai\naid: venice-ai\nurl: https://docs.venice.ai/overview/deprecations\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 7–15 days\n  text: When a model meets deprecation criteria, we provide 7–15 days’ notice before removal.\nsupport_window:\n  period: 30 days\n  text: Models remain listed for 30 days after their removal date.\nannouncement_channels:\n- channel: dashboard\n  text: The List Models API endpoint (models with a scheduled retirement include a deprecation object)\n- channel: changelog\n  text: Our changelog\n- channel: email\n  text: Email notifications, sent automatically if you’ve\
  \ called the model in the past 15 days\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: new model ID with version suffix\n  text: If there’s a breaking change, we will release a new model ID (for example, add a version like v2).\nbreaking_change_definition:\n  text: If there’s a breaking change, we will release a new model ID (for example, add a version like v2). If there\n    are no breaking changes, we may update the existing model and will communicate significant changes.\n"
source_yaml_url: https://artifacts.apis.io/venice-ai/deprecation/venice-ai-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 7 quoted statements, read from Venice.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- Image Generation
- Video Generation
- Text-to-Speech
- Embeddings
- Privacy
- OpenAI-Compatible
- x402
---
