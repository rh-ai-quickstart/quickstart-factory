# Shared FSC order contract

Use the Field Sourced Content template as the starting reference for Helm and Ansible GitOps patterns and the Showroom layout. [Field Sourced Content template](https://github.com/rhpds/field-sourced-content-template)

Use the contract below and the operator's order settings to design the port. For a provider-specific detail that could change the design, check the current order form or ask the RHDP operator a focused question. [Shared catalog](https://catalog.demo.redhat.com/catalog?item=babylon-catalog-prod/published.ocp-field-asset-shared.prod) · [Dedicated catalog](https://catalog.demo.redhat.com/catalog?item=babylon-catalog-prod/published.ocp-field-asset.prod)

| Consumer | Inputs and design implications |
| --- | --- |
| Parent Helm chart | FSC creates an Argo CD Application targeting the order's Git URL, revision and path. Put the chart at `deploy/rhdp/`. For an app of apps, check that child paths exist on the revision they reference. |
| Seat provisioning | The operator selects **User Count**. The chart receives `user.count` and must be able to derive `user1` through `userN` from that count alone. Use the same identities for resources, access grants and learner links, with `guid` and `deployer.domain` where needed. |
| Platform dependencies | Select only the bases the exercise uses. Check `bases.*` flags before relying on base workloads. Consider [FSC-provided LiteMaaS](#fsc-provided-litemaas) for hosted model access. |
| Showroom | The order reads root `site.yml`, `ui-config.yml`, and `content/antora.yml` from the same revision. Use Antora attributes such as `{guid}` and `{user}` in pages and the supported UI substitutions such as `${GUID}`, `${USER}`, and `${DOMAIN}` in tabs. Compare a rendered learner link to its actual route. OpenShift console links open externally. Successful catalog provisioning can precede guide readiness. |

Use the network remediation port on `main` as a maintained example. Its hub/edge split, model, automation controller and mocked ticketing system serve its own walkthrough. See `deploy/verify-rhdp.py` for render assertions and `content/modules/ROOT/partials/seat-namespaces.adoc` for seat-aware guide text. Record the exact quickstart revision used for pilot evidence. [Reference port on main](https://github.com/rh-ai-quickstart/ai-driven-network-remediation/tree/main/deploy/rhdp)

## GitOps extensions

Use the ordered GitOps chart to add capabilities the lab needs or configure services supplied by the base. The FSC template shows both Helm child Applications and an Ansible Runner job. Choose a setup the selected provider permits. Record what comes from the order, what GitOps sets up, the installer identity and permissions, and whether setup runs once per order or per seat. Define the readiness signal for dependent workloads and verify it in the pilot.

Network Remediation orders base AAP and LiteMaaS. Its RHDP chart supplies the LiteMaaS configuration for Ansible Lightspeed, and a GitOps bootstrap job enables Lightspeed on the existing AAP instance. The bootstrap waits for the operator-issued Lightspeed credential, and a later provisioning job sets up controller resources for each seat. Use this pattern when the author wants learners to exercise a live integration that needs setup after the base is installed. [Network Remediation AAP chart](https://github.com/rh-ai-quickstart/ai-driven-network-remediation/blob/main/deploy/rhdp/templates/aap.yaml) · [Bootstrap job](https://github.com/rh-ai-quickstart/ai-driven-network-remediation/blob/main/deploy/rhdp/files/aap/bootstrap.py)

## FSC-provided LiteMaaS

Shared FSC can provision an OpenAI-compatible endpoint through **Enable LiteMaaS/MaaS API Keys**. Use it when an available model supports the walkthrough. Keep a custom model or serving stack when the exercise depends on it. If using LiteMaaS, record the selected model and choose a key duration that covers the pilot or workshop. [Shared FSC order form](https://catalog.demo.redhat.com/catalog?item=babylon-catalog-prod/published.ocp-field-asset-shared.prod)

FSC injects `litemaas.enabled` into the parent Helm chart. When the plan uses LiteMaaS, map the injected `litemaas.apiUrl`, `litemaas.apiKey`, and `litemaas.model` to the client's base URL, credential, and model. Report missing required values as an order configuration error. Pass the key to server-side consumers through a Secret reference. The chart receives a single `litemaas.apiKey` value. If learners need API credentials of their own, verify the provider's per-seat delivery. [Field-content Helm injection](https://github.com/rhpds/core_workloads/blob/main/roles/ocp4_workload_field_content/tasks/workload.yml#L49-L63)

When using LiteMaaS, verify the mapping with synthetic values in local renders. In the two-seat pilot, exercise a model-backed action from each seat and record the outcome without recording credentials.
