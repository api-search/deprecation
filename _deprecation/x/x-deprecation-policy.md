---
api_specs:
- filename: x-account-activity-api-openapi.yml
  format: yaml
  label: X Account Activity API
  slug: x-account-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-account-activity-api-openapi.yml
- filename: x-account-api-openapi.yml
  format: yaml
  label: X Account API
  slug: x-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-account-api-openapi.yml
- filename: x-activity-api-openapi.yml
  format: yaml
  label: X Activity API
  slug: x-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-activity-api-openapi.yml
- filename: x-articles-api-openapi.yml
  format: yaml
  label: X Articles API
  slug: x-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-articles-api-openapi.yml
- filename: x-bots-api-openapi.yml
  format: yaml
  label: X Bots API
  slug: x-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-bots-api-openapi.yml
- filename: x-broadcasts-api-openapi.yml
  format: yaml
  label: X Broadcasts API
  slug: x-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-broadcasts-api-openapi.yml
- filename: x-chat-api-openapi.yml
  format: yaml
  label: X Chat API
  slug: x-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-chat-api-openapi.yml
- filename: x-communities-api-openapi.yml
  format: yaml
  label: X Communities API
  slug: x-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-communities-api-openapi.yml
- filename: x-community-notes-api-openapi.yml
  format: yaml
  label: X Community Notes API
  slug: x-community-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-community-notes-api-openapi.yml
- filename: x-compliance-api-openapi.yml
  format: yaml
  label: X Compliance API
  slug: x-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-compliance-api-openapi.yml
- filename: x-connections-api-openapi.yml
  format: yaml
  label: X Connections API
  slug: x-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-connections-api-openapi.yml
- filename: x-direct-messages-api-openapi.yml
  format: yaml
  label: X Direct Messages API
  slug: x-direct-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-direct-messages-api-openapi.yml
- filename: x-general-api-openapi.yml
  format: yaml
  label: X General API
  slug: x-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-general-api-openapi.yml
- filename: x-lists-api-openapi.yml
  format: yaml
  label: X Lists API
  slug: x-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-lists-api-openapi.yml
- filename: x-media-api-openapi.yml
  format: yaml
  label: X Media API
  slug: x-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-media-api-openapi.yml
- filename: x-news-api-openapi.yml
  format: yaml
  label: X News API
  slug: x-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-news-api-openapi.yml
- filename: x-posts-api-openapi.yml
  format: yaml
  label: X Posts API
  slug: x-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-posts-api-openapi.yml
- filename: x-spaces-api-openapi.yml
  format: yaml
  label: X Spaces API
  slug: x-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-spaces-api-openapi.yml
- filename: x-stream-api-openapi.yml
  format: yaml
  label: X Stream API
  slug: x-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-stream-api-openapi.yml
- filename: x-trends-api-openapi.yml
  format: yaml
  label: X Trends API
  slug: x-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-trends-api-openapi.yml
- filename: x-usage-api-openapi.yml
  format: yaml
  label: X Usage API
  slug: x-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-usage-api-openapi.yml
- filename: x-users-api-openapi.yml
  format: yaml
  label: X Users API
  slug: x-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-users-api-openapi.yml
- filename: x-webhooks-api-openapi.yml
  format: yaml
  label: X Webhooks API
  slug: x-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x/openapi/x-webhooks-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Changelog All platform changes and updates.
  - channel: other
    text: Forum Announcements Breaking change notices.
  breaking_change_definition:
    text: Removing an endpoint Removing a response field Removing a query parameter Adding a new required parameter Changing a field’s data type Renaming a field or resource Changing response codes or error types Modifying authorization scopes
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: Deprecated version continues to work for a defined period
  versioning_scheme:
    text: The X API uses version numbers in endpoint paths to provide stability while allowing for evolution.
    value: major version numbers in endpoint paths
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: X
provenance_date: '2026-11-10'
provider_name: X
provider_slug: x
slug: x-deprecation-policy
source_date: '2026-11-10'
source_filename: x-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.x.com/x-api/fundamentals/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: X\naid: x\nurl: https://docs.x.com/x-api/fundamentals/versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: Deprecated version continues to work for a defined period\nannouncement_channels:\n- channel: changelog\n  text: Changelog All platform changes and updates.\n- channel: other\n  text: Forum Announcements Breaking change notices.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: major version numbers in endpoint paths\n  text: The X API uses version numbers in endpoint paths to provide\
  \ stability while allowing for evolution.\nbreaking_change_definition:\n  text: Removing an endpoint Removing a response field Removing a query parameter Adding a new required parameter\n    Changing a field’s data type Renaming a field or resource Changing response codes or error types Modifying authorization\n    scopes\n"
source_yaml_url: https://artifacts.apis.io/x/deprecation/x-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from X's own page on 2026-11-10.
synthetic: false
tags:
- Spaces
- Conversations
- X
- Social
- Social Media
- Posts
- User
- Direct Messages
- Streaming
- Webhook
- Real-Time
- Trends
- Media
- Content
- Agents
- MCP
- A2A
---
