---
api_specs:
- filename: active-directory-app-role-assignments-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory App Role Assignments API
  slug: active-directory-app-role-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-app-role-assignments-api-openapi.yml
- filename: active-directory-applications-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Applications API
  slug: active-directory-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-applications-api-openapi.yml
- filename: active-directory-members-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Members API
  slug: active-directory-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-members-api-openapi.yml
- filename: active-directory-owners-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Owners API
  slug: active-directory-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-owners-api-openapi.yml
- filename: active-directory-service-principals-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Service Principals API
  slug: active-directory-service-principals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-service-principals-api-openapi.yml
- filename: active-directory-users-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Users API
  slug: active-directory-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-users-api-openapi.yml
- filename: active-directory-directory-roles-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Roles API
  slug: microsoft-active-directory-directory-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-directory-roles-api-openapi.yml
- filename: active-directory-groups-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Groups API
  slug: active-directory-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-groups-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Microsoft Graph has a log of changes across versions.
  - channel: other
    source: https://learn.microsoft.com/en-us/graph/migrate-azure-ad-graph-overview
    text: 'For more information on the latest announcement, see Important: Update on Azure AD Graph API retirement .'
  breaking_change_definition:
    text: 'The following are examples of nonbackward compatible changes:'
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 24 months
    text: Microsoft declares a version as deprecated at least 24 months in advance of retiring it.
  support_window:
    period: 24 months
    text: we'll no longer support it 24 months after the announcement.
  versioning_scheme:
    text: we increment the API version number for any nonbackward compatible changes to the API.
    value: version number incremented for nonbackward compatible changes
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Microsoft Active Directory
provenance_date: '2026-11-09'
provider_name: Microsoft Active Directory
provider_slug: active-directory
slug: active-directory-deprecation-policy
source_date: '2026-11-09'
source_filename: active-directory-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://learn.microsoft.com/en-us/graph/versioning-and-support
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Microsoft Active Directory\naid: active-directory\nurl: https://learn.microsoft.com/en-us/graph/versioning-and-support\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://learn.microsoft.com/en-us/graph/migrate-azure-ad-graph-overview\n  - https://learn.microsoft.com/en-us/graph/versioning-and-support\nminimum_notice:\n  period: 24 months\n  text: Microsoft declares a version as deprecated at least 24 months in advance of retiring it.\nsupport_window:\n  period: 24 months\n  text: we'll no longer support it 24 months after the announcement.\nannouncement_channels:\n- channel: changelog\n  text: Microsoft\
  \ Graph has a log of changes across versions.\n- channel: other\n  text: 'For more information on the latest announcement, see Important: Update on Azure AD Graph API retirement\n    .'\n  source: https://learn.microsoft.com/en-us/graph/migrate-azure-ad-graph-overview\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: version number incremented for nonbackward compatible changes\n  text: we increment the API version number for any nonbackward compatible changes to the API.\nbreaking_change_definition:\n  text: 'The following are examples of nonbackward compatible changes:'\n"
source_yaml_url: https://artifacts.apis.io/active-directory/deprecation/active-directory-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Microsoft Active Directory's own page on 2026-11-09.
synthetic: false
tags:
- Active Directory
- Authentication
- Authorization
- Directory Services
- Identity and Access Management
- Microsoft Entra
- Zero Trust
---
