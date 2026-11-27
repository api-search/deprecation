---
api_specs:
- filename: amazon-scraper-api-amazon-api-openapi.yml
  format: yaml
  label: Amazon Scraper API Amazon API
  slug: amazon-scraper-api-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-scraper-api/openapi/amazon-scraper-api-amazon-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: email
    text: Breaking API changes are announced 14 days in advance via email + this page.
  - channel: changelog
    text: Every visible change to the API, the SDKs, and the dashboard.
  breaking_change_definition:
    text: null
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 14 days
    text: Breaking API changes are announced 14 days in advance via email + this page.
  support_window:
    period: 90 days
    text: Old prefix will keep returning values for 90 days, then be removed.
  versioning_scheme:
    text: '/v1/amazon/search : two new response fields.'
    value: v1
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Amazon Scraper API
provenance_date: '2026-11-09'
provider_name: Amazon Scraper API
provider_slug: amazon-scraper-api
slug: amazon-scraper-api-deprecation-policy
source_date: '2026-11-09'
source_filename: amazon-scraper-api-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://amazonscraperapi.com/docs/changelog
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Amazon Scraper API\naid: amazon-scraper-api\nurl: https://amazonscraperapi.com/docs/changelog\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 14 days\n  text: Breaking API changes are announced 14 days in advance via email + this page.\nsupport_window:\n  period: 90 days\n  text: Old prefix will keep returning values for 90 days, then be removed.\nannouncement_channels:\n- channel: email\n  text: Breaking API changes are announced 14 days in advance via email + this page.\n- channel: changelog\n  text: Every visible change to the API, the SDKs, and the dashboard.\nheaders:\n  deprecation: null\n\
  \  sunset: null\n  text: null\nversioning_scheme:\n  value: v1\n  text: '/v1/amazon/search : two new response fields.'\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/amazon-scraper-api/deprecation/amazon-scraper-api-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
summary_line: 5 quoted statements, read from Amazon Scraper API's own page on 2026-11-09.
synthetic: false
tags:
- Web Scraping
- Data Extraction
- E-Commerce Data
- Amazon
- marketplace data
- Product Intelligence
- Price Monitoring
- Competitor Research
- MCP
- Agent Tooling
---
