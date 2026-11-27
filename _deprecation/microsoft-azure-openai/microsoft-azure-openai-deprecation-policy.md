---
api_specs:
- filename: azure-openai-asyncapi.yml
  format: yaml
  label: Azure OpenAI Inference REST API
  slug: inference-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/azure-openai/asyncapi/azure-openai-asyncapi.yml
- filename: microsoft-azure-openai-batch-api-openapi.yml
  format: yaml
  label: 'Azure OpenAI Service Batch: API'
  slug: microsoft-azure-openai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-openai/openapi/microsoft-azure-openai-batch-api-openapi.yml
- filename: microsoft-azure-openai-deployments-api-openapi.yml
  format: yaml
  label: Azure OpenAI Service Deployments API
  slug: microsoft-azure-openai-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-openai/openapi/microsoft-azure-openai-deployments-api-openapi.yml
- filename: microsoft-azure-openai-files-api-openapi.yml
  format: yaml
  label: 'Azure OpenAI Service Files: API'
  slug: microsoft-azure-openai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-openai/openapi/microsoft-azure-openai-files-api-openapi.yml
- filename: microsoft-azure-openai-fine-tuning-api-openapi.yml
  format: yaml
  label: 'Azure OpenAI Service Fine Tuning: API'
  slug: microsoft-azure-openai-fine-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-openai/openapi/microsoft-azure-openai-fine-tuning-api-openapi.yml
- filename: microsoft-azure-openai-models-api-openapi.yml
  format: yaml
  label: 'Azure OpenAI Service Models: API'
  slug: microsoft-azure-openai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-openai/openapi/microsoft-azure-openai-models-api-openapi.yml
- filename: microsoft-azure-openai-uploadfile-api-openapi.yml
  format: yaml
  label: 'Azure OpenAI Service Upload File: API'
  slug: microsoft-azure-openai-uploadfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-openai/openapi/microsoft-azure-openai-uploadfile-api-openapi.yml
claim_count: 2
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: The following sections summarize changes between API versions.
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
    period: null
    text: null
  versioning_scheme:
    text: api-version is no longer a required parameter with the v1 GA API.
    value: api-version date-based; v1 without api-version
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Azure OpenAI Service
provenance_date: '2026-11-10'
provider_name: Azure OpenAI Service
provider_slug: microsoft-azure-openai
slug: microsoft-azure-openai-deprecation-policy
source_date: '2026-11-10'
source_filename: microsoft-azure-openai-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Azure OpenAI Service\naid: microsoft-azure-openai\nurl: https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: The following sections summarize changes between API versions.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: api-version date-based; v1 without api-version\n  text: api-version is no longer a required parameter with the v1 GA API.\nbreaking_change_definition:\n\
  \  text: null\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-openai/deprecation/microsoft-azure-openai-deprecation-policy.yml
stated_fields:
- announcement_channels
- versioning_scheme
summary_line: 2 quoted statements, read from Azure OpenAI Service's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Embeddings
- GPT
- Generative AI
- LLM
- OpenAI
---
