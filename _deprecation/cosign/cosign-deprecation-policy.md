---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: Sigstore Rekor API (consumed)
  slug: rekor-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/sigstore/rekor/main/openapi.yaml
- filename: fulcio.swagger.json
  format: json
  label: Sigstore Fulcio API (consumed)
  slug: fulcio-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/sigstore/fulcio/main/fulcio.swagger.json
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: A release note at the introduction of the deprecation, along with the removal of the behavior.
  - channel: other
    text: When users invoke the deprecated behavior, print a deprecation message to standard error.
  breaking_change_definition:
    text: Major version increases. These are "large changes." You should expect to need to rewrite scripts after these.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 6 months
    text: For GA features, that period is 6 months from the Cosign release in which the deprecation was first announced
  support_window:
    period: null
    text: the first subsequent Cosign release should remove that feature
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Cosign
provenance_date: '2026-11-09'
provider_name: Cosign
provider_slug: cosign
slug: cosign-deprecation-policy
source_date: '2026-11-09'
source_filename: cosign-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://github.com/sigstore/cosign/blob/main/VERSIONING.md
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Cosign\naid: cosign\nurl: https://github.com/sigstore/cosign/blob/main/VERSIONING.md\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 6 months\n  text: For GA features, that period is 6 months from the Cosign release in which the deprecation was first announced\nsupport_window:\n  period: null\n  text: the first subsequent Cosign release should remove that feature\nannouncement_channels:\n- channel: changelog\n  text: A release note at the introduction of the deprecation, along with the removal of the behavior.\n- channel: other\n  text: When users invoke the deprecated behavior, print a deprecation\
  \ message to standard error.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: Major version increases. These are \"large changes.\" You should expect to need to rewrite scripts after these.\n"
source_yaml_url: https://artifacts.apis.io/cosign/deprecation/cosign-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- breaking_change_definition
summary_line: 5 quoted statements, read from Cosign's own page on 2026-11-09.
synthetic: false
tags:
- Apache 2.0
- Attestation
- CLI
- Code Signing
- Containers
- Fulcio
- Go
- Keyless
- OCI
- OpenID Connect
- Open Source
- Rekor
- Sigstore
- Supply Chain
- Transparency Log
- Verification
---
