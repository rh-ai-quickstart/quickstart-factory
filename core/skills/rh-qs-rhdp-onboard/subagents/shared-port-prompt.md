---
description: Implement and locally test an approved Shared FSC port.
---

# Implement an approved Shared FSC configuration

Inputs are the resolved repository and active, validated onboarding spec. Read the [Shared FSC contract](../references/shared-fsc.md). Work in the quickstart checkout. The Showroom author owns root `site.yml`, `ui-config.yml`, and `content/`.

Create or adapt the Helm entry point `deploy/rhdp/`. Use the existing charts and images and confine RHDP-specific behavior to the wrapper and its values where possible. Apply the approved source and standard chart changes. Surface additional changes in those areas to the orchestrator before editing. Use order-supplied Git URL and revision for same-repository child Applications. Render resources from the ordered user list. Namespace or otherwise isolate writable state, identities, routes and permissions per learner. Check names in shared external systems too. Provision shared services once. Re-syncing the chart should converge without erasing learner state or creating duplicate resources. Keep fixtures synthetic and committed values credential-free.

Add repeatable offline checks through the repo's normal test entry point. Exercise one and two seats using the catalog input shape. Inspect rendered objects, including child chart outputs where used, for correct resource ownership, access bindings, distinct names/URLs, configured dependencies and consistent revision. Run those checks and regression checks for the ordinary deployment. Use Factory-permitted Helm and Makefile operations.

Return the changed paths, exact commands and results, order settings, and actual seat URLs, projects, login and attribute substitutions. Flag differences from the approved inputs immediately so the orchestrator can coordinate guide updates. For rebuilt images, give the build and publication steps and the chart values that select them. Identify any checks that still require an ordered environment.
