---
api_specs:
- filename: kubernetes-autoscaling-api-openapi.yml
  format: yaml
  label: Kubernetes Autoscaling API
  slug: kubernetes-autoscaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-autoscaling-api-openapi.yml
- filename: kubernetes-cluster-api-openapi.yml
  format: yaml
  label: Kubernetes Cluster API
  slug: kubernetes-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-cluster-api-openapi.yml
- filename: kubernetes-config-api-openapi.yml
  format: yaml
  label: Kubernetes Config API
  slug: kubernetes-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-config-api-openapi.yml
- filename: kubernetes-events-api-openapi.yml
  format: yaml
  label: Kubernetes Events API
  slug: kubernetes-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-events-api-openapi.yml
- filename: kubernetes-namespaces-api-openapi.yml
  format: yaml
  label: Kubernetes Namespaces API
  slug: kubernetes-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-namespaces-api-openapi.yml
- filename: kubernetes-rbac-api-openapi.yml
  format: yaml
  label: Kubernetes RBAC API
  slug: kubernetes-rbac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-rbac-api-openapi.yml
- filename: kubernetes-workloads-api-openapi.yml
  format: yaml
  label: Kubernetes Workloads API
  slug: kubernetes-workloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes/openapi/kubernetes-workloads-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: other
    text: We document and announce the deprecation in sync with release X+1.
  breaking_change_definition:
    text: Once an API element has been added to an API group at a particular version, it can not be removed from that version or have its behavior significantly changed, regardless of track.
  headers:
    deprecation: null
    sunset: null
    text: Returns a Warning header (as defined in RFC7234, Section 5.5 ) in the API response.
  minimum_notice:
    period: null
    text: null
  support_window:
    period: 1 year
    text: 'Rule #7: Deprecated behaviors must function for no less than 1 year after their announced deprecation.'
  versioning_scheme:
    text: each API group is independently versioned.
    value: Independently versioned API groups with v1alpha1, v1beta1 and v1 tracks
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Kubernetes
provenance_date: '2026-11-09'
provider_name: Kubernetes
provider_slug: kubernetes
slug: kubernetes-deprecation-policy
source_date: '2026-11-09'
source_filename: kubernetes-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://kubernetes.io/docs/reference/deprecation-policy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Kubernetes\naid: kubernetes\nurl: https://kubernetes.io/docs/reference/deprecation-policy/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: 1 year\n  text: 'Rule #7: Deprecated behaviors must function for no less than 1 year after their announced deprecation.'\nannouncement_channels:\n- channel: other\n  text: We document and announce the deprecation in sync with release X+1.\nheaders:\n  deprecation: null\n  sunset: null\n  text: Returns a Warning header (as defined in RFC7234, Section 5.5 ) in the API response.\nversioning_scheme:\n  value: Independently\
  \ versioned API groups with v1alpha1, v1beta1 and v1 tracks\n  text: each API group is independently versioned.\nbreaking_change_definition:\n  text: Once an API element has been added to an API group at a particular version, it can not be removed from that\n    version or have its behavior significantly changed, regardless of track.\n"
source_yaml_url: https://artifacts.apis.io/kubernetes/deprecation/kubernetes-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from Kubernetes's own page on 2026-11-09.
synthetic: false
tags:
- Automation
- Cloud-Native
- CNCF
- Containers
- Deployment
- Open Source
- Scaling
- Container Orchestration
---
