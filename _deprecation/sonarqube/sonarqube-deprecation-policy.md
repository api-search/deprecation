---
api_specs:
- filename: sonarqube-issues-api-openapi.yml
  format: yaml
  label: SonarQube Issues API
  slug: sonarqube-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarqube/openapi/sonarqube-issues-api-openapi.yml
- filename: sonarqube-measures-api-openapi.yml
  format: yaml
  label: SonarQube Measures API
  slug: sonarqube-measures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarqube/openapi/sonarqube-measures-api-openapi.yml
- filename: sonarqube-projects-api-openapi.yml
  format: yaml
  label: SonarQube Projects API
  slug: sonarqube-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarqube/openapi/sonarqube-projects-api-openapi.yml
- filename: sonarqube-quality-gates-api-openapi.yml
  format: yaml
  label: SonarQube Quality Gates API
  slug: sonarqube-quality-gates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarqube/openapi/sonarqube-quality-gates-api-openapi.yml
- filename: sonarqube-rules-api-openapi.yml
  format: yaml
  label: SonarQube Rules API
  slug: sonarqube-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarqube/openapi/sonarqube-rules-api-openapi.yml
- filename: sonarqube-system-api-openapi.yml
  format: yaml
  label: SonarQube System API
  slug: sonarqube-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarqube/openapi/sonarqube-system-api-openapi.yml
- filename: sonarqube-users-api-openapi.yml
  format: yaml
  label: SonarQube Users API
  slug: sonarqube-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sonarqube/openapi/sonarqube-users-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Feature removals and deprecations are announced in the Release notes .
  - channel: other
    text: Plugin API deprecations are announced in the sonar-plugi-api GitHub repository .
  breaking_change_definition:
    text: A backward-incompatible change or dropping of a public API endpoint, a workflow, or a feature is subject to the deprecation.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 6 months
    text: A deprecated feature can be dropped in the next Q1 LTA release after deprecation, with a minimum of 6 months after deprecation.
  support_window:
    period: null
    text: A deprecated API component must be fully supported until its drop
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: SonarQube
provenance_date: '2026-11-10'
provider_name: SonarQube
provider_slug: sonarqube
slug: sonarqube-deprecation-policy
source_date: '2026-11-10'
source_filename: sonarqube-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.sonarsource.com/sonarqube-server/server-update-and-maintenance/maintenance/deprecations/deprecation-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: SonarQube\naid: sonarqube\nurl: https://docs.sonarsource.com/sonarqube-server/server-update-and-maintenance/maintenance/deprecations/deprecation-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 6 months\n  text: A deprecated feature can be dropped in the next Q1 LTA release after deprecation, with a minimum of 6 months\n    after deprecation.\nsupport_window:\n  period: null\n  text: A deprecated API component must be fully supported until its drop\nannouncement_channels:\n- channel: changelog\n  text: Feature removals and deprecations are announced in the Release notes .\n- channel: other\n\
  \  text: Plugin API deprecations are announced in the sonar-plugi-api GitHub repository .\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: A backward-incompatible change or dropping of a public API endpoint, a workflow, or a feature is subject\n    to the deprecation.\n"
source_yaml_url: https://artifacts.apis.io/sonarqube/deprecation/sonarqube-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- breaking_change_definition
summary_line: 5 quoted statements, read from SonarQube's own page on 2026-11-10.
synthetic: false
tags:
- Code Quality
- Developer Tools
- DevOps
- Security
- Static Analysis
- Code Security
- SAST
---
