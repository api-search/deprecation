---
api_specs:
- filename: socket-alerts-api-openapi.yml
  format: yaml
  label: Socket Alerts API
  slug: socket-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-alerts-api-openapi.yml
- filename: socket-api-tokens-api-openapi.yml
  format: yaml
  label: Socket API Tokens API
  slug: socket-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-api-tokens-api-openapi.yml
- filename: socket-audit-log-api-openapi.yml
  format: yaml
  label: Socket Audit Log API
  slug: socket-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-audit-log-api-openapi.yml
- filename: socket-dependencies-api-openapi.yml
  format: yaml
  label: Socket Dependencies API
  slug: socket-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-dependencies-api-openapi.yml
- filename: socket-deprecated-api-openapi.yml
  format: yaml
  label: Socket Deprecated API
  slug: socket-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-deprecated-api-openapi.yml
- filename: socket-diff-scans-api-openapi.yml
  format: yaml
  label: Socket Diff Scans API
  slug: socket-diff-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-diff-scans-api-openapi.yml
- filename: socket-fixes-api-openapi.yml
  format: yaml
  label: Socket Fixes API
  slug: socket-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-fixes-api-openapi.yml
- filename: socket-full-scans-api-openapi.yml
  format: yaml
  label: Socket Full Scans API
  slug: socket-full-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-full-scans-api-openapi.yml
- filename: socket-license-policy-api-openapi.yml
  format: yaml
  label: Socket License Policy API
  slug: socket-license-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-license-policy-api-openapi.yml
- filename: socket-metadata-api-openapi.yml
  format: yaml
  label: Socket Metadata API
  slug: socket-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-metadata-api-openapi.yml
- filename: socket-org-settings-api-openapi.yml
  format: yaml
  label: Socket Org Settings API
  slug: socket-org-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-org-settings-api-openapi.yml
- filename: socket-org-snapshots-api-openapi.yml
  format: yaml
  label: Socket Org Snapshots API
  slug: socket-org-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-org-snapshots-api-openapi.yml
- filename: socket-packages-api-openapi.yml
  format: yaml
  label: Socket Packages API
  slug: socket-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-packages-api-openapi.yml
- filename: socket-repo-labels-api-openapi.yml
  format: yaml
  label: Socket Repo Labels API
  slug: socket-repo-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-repo-labels-api-openapi.yml
- filename: socket-repos-api-openapi.yml
  format: yaml
  label: Socket Repos API
  slug: socket-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-repos-api-openapi.yml
- filename: socket-security-policy-api-openapi.yml
  format: yaml
  label: Socket Security Policy API
  slug: socket-security-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-security-policy-api-openapi.yml
- filename: socket-telemetry-api-openapi.yml
  format: yaml
  label: Socket Telemetry API
  slug: socket-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-telemetry-api-openapi.yml
- filename: socket-threat-feed-api-openapi.yml
  format: yaml
  label: Socket Threat Feed API
  slug: socket-threat-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-threat-feed-api-openapi.yml
- filename: socket-triage-api-openapi.yml
  format: yaml
  label: Socket Triage API
  slug: socket-triage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-triage-api-openapi.yml
- filename: socket-webhooks-api-openapi.yml
  format: yaml
  label: Socket Webhooks API
  slug: socket-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socket/openapi/socket-webhooks-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: header
    text: Deprecated endpoints are marked with a deprecated tag in our API documentation
  - channel: email
    text: These may also be supplemented with email notifications, blog posts or account manager outreach.
  - channel: blog
    text: These may also be supplemented with email notifications, blog posts or account manager outreach.
  breaking_change_definition:
    text: null
  headers:
    deprecation: true
    sunset: true
    text: Deprecation headers are sent to clients making requests to deprecated endpoints
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Socket
provenance_date: '2026-11-10'
provider_name: Socket
provider_slug: socket
slug: socket-deprecation-policy
source_date: '2026-11-10'
source_filename: socket-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.socket.dev/reference/api-lifecycle-and-deprecation-process
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Socket\naid: socket\nurl: https://docs.socket.dev/reference/api-lifecycle-and-deprecation-process\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: header\n  text: Deprecated endpoints are marked with a deprecated tag in our API documentation\n- channel: email\n  text: These may also be supplemented with email notifications, blog posts or account manager outreach.\n- channel: blog\n  text: These may also be supplemented with email notifications, blog posts or account manager outreach.\nheaders:\n\
  \  deprecation: true\n  sunset: true\n  text: Deprecation headers are sent to clients making requests to deprecated endpoints\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/socket/deprecation/socket-deprecation-policy.yml
stated_fields:
- announcement_channels
- headers
summary_line: 4 quoted statements, read from Socket's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Software Supply Chain Security
- Dependency Scanning
- Software Composition Analysis
- Vulnerability Management
- Open Source Security
- DevSecOps
- SBOM
- Package Analysis
---
