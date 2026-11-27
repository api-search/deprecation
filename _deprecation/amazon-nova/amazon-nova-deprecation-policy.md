---
api_specs:
- filename: amazon-nova-async-api-openapi.yml
  format: yaml
  label: Amazon Nova Async API
  slug: amazon-nova-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-nova/openapi/amazon-nova-async-api-openapi.yml
- filename: amazon-nova-inference-api-openapi.yml
  format: yaml
  label: Amazon Nova Inference API
  slug: amazon-nova-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-nova/openapi/amazon-nova-inference-api-openapi.yml
claim_count: 3
description: ''
doc:
  announcement_channels:
  - channel: other
    text: At the beginning of the Legacy period, we notify you of the EOL date for the model.
  breaking_change_definition:
    text: null
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: Most models have a 6-month Legacy period.
  support_window:
    period: 15 days
    text: Once the Legacy period begins, new customers can't adopt the model, and existing customers may lose access after 15 days of inactivity.
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Amazon Nova
provenance_date: '2026-11-09'
provider_name: Amazon Nova
provider_slug: amazon-nova
slug: amazon-nova-deprecation-policy
source_date: '2026-11-09'
source_filename: amazon-nova-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Amazon Nova\naid: amazon-nova\nurl: https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: Most models have a 6-month Legacy period.\nsupport_window:\n  period: 15 days\n  text: Once the Legacy period begins, new customers can't adopt the model, and existing customers may lose access\n    after 15 days of inactivity.\nannouncement_channels:\n- channel: other\n  text: At the beginning of the Legacy period, we notify you of the EOL date for the model.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n\
  \  value: null\n  text: null\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/amazon-nova/deprecation/amazon-nova-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
summary_line: 3 quoted statements, read from Amazon Nova's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Foundation Models
- Generative AI
- Image Generation
- Machine Learning
- Multi-Modal
- Speech
- Video Generation
---
