# RHDP onboarding spec

Save decisions under the resolved quickstart's `.qs-factory/pipeline/`. Start with the draft walkthrough and refine it as deployment options become clear. Record approval of the walkthrough and deployment once the author agrees to the plan. This abbreviated Shared example illustrates the fields before approval.

```yaml
spec_version: 1
quickstart_name: Document Search
slug: document-search
skill: rh-qs-rhdp-onboard
created_at: "2026-12-03T12:00:00Z"
inputs:
  prior_manifests: []
  user_inputs: ["Each learner uploads a document and finds a passage in it."]
dependencies: []
components:
  walkthrough:
    approved: false
    steps:
      - action: Upload the provided document using the seat URL.
        needs: Learner login and a sample document.
        observe: The uploaded document is available for search.
      - action: Search for the sample phrase.
        needs: The upload has finished indexing.
        observe: A matching passage links to the learner's document.
  fit:
    result: shared
    evidence: ["Learner creates documents through the app. The indexer writes to its seat's volume."]
  deployment:
    approved: false
    order: {provider: CNV, bases: [], model_access: unused}
    shared: [read-only sample document]
    per_seat: [app, indexer, volume, route]
    integrations: [real indexing and search]
    access: >-
      Each numbered learner logs in with their RHDP seat identity. Seat project
      names follow docsearch-{guid}-{user}. The guide links to
      https://docsearch-{guid}-{user}.{openshift_cluster_ingress_domain}/.
      The app tab uses https://docsearch-${GUID}-${USER}.${DOMAIN}/.
    initial_state: Empty index with the sample document available for upload.
    changes:
      - Use wrapper values to give each seat its own volume and route.
  showroom:
    status: pending
    target: content/modules/ROOT/pages/
acceptance_criteria:
  - id: ac-1
    description: Each seat can retrieve the document it uploaded.
    validation: Operator observes the agreed outcome in the two-seat pilot.
    requires_user_approval: false
  - id: ac-2
    description: The chart derives seat identities from `user.count` and assigns the correct routes and volumes to each learner.
    validation: Inspect one-seat and two-seat Helm renders.
    requires_user_approval: false
validation_rules:
  - id: vr-1
    check: The selected order supplies user.count and deployer.domain, and the proposed seat mapping uses them to derive numbered identities and URLs.
    severity: blocker
```

Use `dedicated` or `unknown` in `fit.result` for those branches and record the learner requirement or unresolved capability under `evidence`. Omit undecided deployment fields. Use `access` for the seat details the chart and guide share. Under `changes`, list any application or standard chart path that needs editing with its reason, impact on ordinary deployments, and image rebuild if applicable.

Use validation rules for design prerequisites and acceptance criteria for results verified after implementation. When resuming an older spec, carry any design rule that requires a rendered chart or a live order into the corresponding acceptance checks. If a prior Factory spec informed the design, record the fields and content hash used under `dependencies`. On resume, compare the fields still relevant to the port.
