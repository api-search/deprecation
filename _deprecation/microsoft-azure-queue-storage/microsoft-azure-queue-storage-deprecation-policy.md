---
api_specs:
- filename: microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Azure Queue Storage API
  slug: microsoft-azure-queue-storage-azure-queue-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml
- filename: microsoft-azure-queue-storage-messages-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Messages API
  slug: microsoft-azure-queue-storage-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-messages-api-openapi.yml
claim_count: 1
description: ''
doc:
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
    text: Azure Storage supports multiple versions. To make a request against Storage, you must specify the version that you want to use for that operation, unless the request is anonymous.
    value: date-based version strings (YYYY-MM-DD)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Azure Queue Storage
provenance_date: '2026-11-10'
provider_name: Azure Queue Storage
provider_slug: microsoft-azure-queue-storage
slug: microsoft-azure-queue-storage-deprecation-policy
source_date: '2026-11-10'
source_filename: microsoft-azure-queue-storage-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://learn.microsoft.com/en-us/rest/api/storageservices/previous-azure-storage-service-versions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Azure Queue Storage\naid: microsoft-azure-queue-storage\nurl: https://learn.microsoft.com/en-us/rest/api/storageservices/previous-azure-storage-service-versions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: date-based version strings (YYYY-MM-DD)\n  text: Azure Storage supports multiple versions. To make a request against Storage, you must specify the version\n    that you want to use for that operation, unless the\
  \ request is anonymous.\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-queue-storage/deprecation/microsoft-azure-queue-storage-deprecation-policy.yml
stated_fields:
- versioning_scheme
summary_line: 1 quoted statement, read from Azure Queue Storage's own page on 2026-11-10.
synthetic: false
tags:
- Asynchronous Processing
- Cloud Storage
- Messaging
- Queues
- Storage
---
