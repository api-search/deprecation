---
api_specs:
- filename: google-pagespeed-pagespeedapi-api-openapi.yml
  format: yaml
  label: Google PageSpeed Pagespeed Pagespeedapi API
  slug: google-pagespeed-pagespeedapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-pagespeed/openapi/google-pagespeed-pagespeedapi-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Release notes for PageSpeed Insights API and PageSpeed Insights UI
  breaking_change_definition:
    text: Lighthouse versions are updated independently, resulting in occasional breaking changes to the API response and the introduction of new audits and categories.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: six months
    text: Previous versions of the PSI API will be deprecated in six months.
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: The API is versioned as v5, however the Lighthouse version is independent and updated regularly.
    value: v5
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Google PageSpeed
provenance_date: '2026-11-09'
provider_name: Google PageSpeed
provider_slug: google-pagespeed
slug: google-pagespeed-deprecation-policy
source_date: '2026-11-09'
source_filename: google-pagespeed-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developers.google.com/speed/docs/insights/release_notes
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Google PageSpeed\naid: google-pagespeed\nurl: https://developers.google.com/speed/docs/insights/release_notes\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: six months\n  text: Previous versions of the PSI API will be deprecated in six months.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: Release notes for PageSpeed Insights API and PageSpeed Insights UI\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: v5\n  text: The API is versioned as v5, however the Lighthouse version is independent and updated\
  \ regularly.\nbreaking_change_definition:\n  text: Lighthouse versions are updated independently, resulting in occasional breaking changes to the API response\n    and the introduction of new audits and categories.\n"
source_yaml_url: https://artifacts.apis.io/google-pagespeed/deprecation/google-pagespeed-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from Google PageSpeed's own page on 2026-11-09.
synthetic: false
tags:
- Core Web Vitals
- Google
- Lighthouse
- Page Speed
- SEO
- Web Performance
---
