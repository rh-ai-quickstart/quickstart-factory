---
name: rh-qs-rhdp-onboard
description: Onboard an existing OpenShift AI quickstart to Red Hat Demo Platform (RHDP). Use for Shared Field Sourced Content (FSC) seat deployments, learner Showroom labs, pilot orders, or assessing whether the learner workflow requires Dedicated FSC.
argument-hint: "[quickstart name or repository URL]"
---

# Onboard a quickstart to RHDP

## Goal

Deliver a working Shared FSC deployment and a Showroom guide for the approved learner walkthrough. Refine the learner walkthrough and deployment together, then ask the author to approve the plan. When the walkthrough requires a dedicated cluster per learner, deliver a Dedicated FSC handoff.

## Inputs

- The target quickstart's name or repository URL. Work from its checkout under `.rhoai-qs/<slug>/`. Both external and Factory-built quickstarts are supported. Factory pipeline history is optional.
- The existing demo, deployment instructions, and any walkthrough or learning objectives from the author.

## Workflow

### Phase 0 — Resolve the target

From the Factory root, run `ls -1 .rhoai-qs/`. Give the complete list, the request, `is_entry_point: false`, and this skill name to the [slug resolver](subagents/validation-skill-prompt.md). For a target repository URL, verify that a matched checkout is its own Git root with that remote. If the target needs a checkout, clone it under `.rhoai-qs/` using the repository name as the slug (choose an unused slug if occupied), then rerun resolution with the updated list and clone slug. Otherwise follow the resolver's confirmation, clarification, or error. Work relative to the resolved checkout.

For a narrower request, use the relevant saved decisions and stop at the requested deliverable.

- For a **fit assessment**, use the supplied walkthrough or infer one from the demo. Return the Phase 2 recommendation, evidence, and any assumption that could change the result. Ask about the learner's intent when it affects fit. Walkthrough approval belongs to full onboarding.
- For a **guide review**, give the existing pages and any available walkthrough to the [Showroom author](subagents/showroom-author-prompt.md#guide-review) for a read-only review. Return the findings.
- For a **pilot follow-up**, match the operator's observations to the tested revision and acceptance criteria. Update the existing [operator report](output-templates.md#shared-pilot) with the results and any outstanding checks.

If an onboarding spec exists, offer to reuse or regenerate it following the Factory's resumability convention in `docs/foundation/pipeline-convention.md`. Check any recorded upstream hashes and flag changed inputs. When continuing, read the spec, any refinement, and the operator report if present. Pick up at the first unfinished step and rerun affected checks if their inputs changed or cannot be verified.

### Phase 1 — Draft the learner walkthrough

Use the demo and any existing author decisions to draft what learners do and observe, including essential starting state or access. Identify which mechanisms matter to the learning objective. Ask a focused question when the answer would change the exercise or deployment options. For full onboarding, save the draft under `components.walkthrough` in `.qs-factory/pipeline/rhdp-onboard-spec.yaml` using the [spec template](spec-template.md). Carry forward any approvals that still apply.

### Phase 2 — Assess fit and agree on the plan

Give the current walkthrough and repository to the [deployment assessor](subagents/deployment-assessor-prompt.md). Use its evidence and the [reasoning guardrails](reasoning-guardrails.md) to refine the plan. Present the recommended option and any consequential choices, such as enabling a live integration through GitOps or adapting what the learner does. Record the result and evidence under `components.fit` for full onboarding.

- **Shared fits.** Recommend a provider, order settings, and any GitOps extensions needed for the walkthrough. Prefer CNV when it supports the plan. Describe the resources and access the learner or operator needs and which integrations are real or simulated.
- **Dedicated required.** Return a [Dedicated handoff](output-templates.md#dedicated-handoff-or-unresolved-capability) when the walkthrough needs an isolated cluster or a capability available only on Dedicated. If an adapted exercise is feasible on Shared, offer that choice before closing the Dedicated branch.
- **Capability unknown.** If a required capability or provisioning permission could invalidate the design, identify the operation and actor and ask RHDP the specific question. Present any feasible alternative to the author while resolving it.

Record the Shared plan in the spec, including seat access, Showroom substitutions, and how each acceptance criterion will be verified. Use synthetic examples or secret references for credentials in the spec, guide, previews, fixtures, and report. Present the walkthrough, deployment choices, and criteria that require author judgment together for approval. Include any application or standard chart changes with the paths, reasons, impact on ordinary deployments, and image rebuilds. Set `approved: true` under `components.walkthrough` and `components.deployment` once the author has approved them.

Give the approved spec to the assessor in a fresh task for [design validation](subagents/deployment-assessor-prompt.md#validate-the-design). Block implementation only on an unresolved issue that could make the approved design infeasible or prevent it from meeting the learner objective or seat isolation. Carry chart assertions into local verification and live outcomes into the pilot. Resolve design blockers in `rhdp-onboard-spec-refined.yaml` beside the original. Get approval again only for changed decisions or expanded scope, including additional application or standard chart edits. Report any blockers that remain after two refinements. Proceed with the approved plan once design blockers are resolved.

### Phase 3 — Implement the Shared port and workshop

Give the active, validated spec path and repository path to the [port implementer](subagents/shared-port-prompt.md), who owns the chart, deployment checks, and approved application changes. Use the [FSC reference](references/shared-fsc.md) for the order contract and reference port.

Give available guide work to the [Showroom author](subagents/showroom-author-prompt.md) with the same inputs. The author owns root `site.yml`, `ui-config.yml`, and `content/`. Run both assignments in parallel when the seat URLs, projects, login, and exercise behavior are settled. If the port must establish any of those details first, wait for that part of its result before drafting the affected exercises. Reconcile both outputs against the same spec before integration checks. Keep the guide in the same quickstart repository and on the same ordered revision as the port.

### Phase 4 — Verify the port and pilot the lab

#### Local verification

Review the port implementer's deployment and one- and two-seat render results against the approved criteria. Run checks with missing evidence or changed inputs, using supported Helm/Makefile operations under `rh-qs-secure`. Direct `oc`, `kubectl`, and cluster API calls are outside this workflow.

When the guide is available, build and inspect it using the [Showroom preview procedure](references/showroom-preview.md). Share the clickable review link as soon as the preview is ready, independently of the operator pilot.

#### Operator pilot

Verify that the [operator recipe](output-templates.md#shared-pilot) points to the tested revision and that each consumer can fetch what it needs, including any rebuilt images. If publication is pending, record the exact steps. Publish, change repository visibility, or place an order only with explicit authorization. The RHDP operator owns the two-seat pilot. Give them the starting state, setup, learner actions, and observations that verify both outcomes and seat isolation. If seat inputs are incomplete, record the provisioning blocker and continue outstanding local checks.

Record pass, fail, or pending evidence for every approved criterion. Route failed local checks to the responsible author or implementer, and rerun affected checks after fixes. Report **pilot pending** with the next action and owner until live criteria have been confirmed on both seats for the tested revision.

## Outputs

| Deliverable | Where to find it in the quickstart |
| --- | --- |
| Approved walkthrough, fit assessment, and deployment decisions | `.qs-factory/pipeline/rhdp-onboard-spec.yaml`, or its refined version |
| Shared FSC chart and learner guide | `deploy/rhdp/`, `content/`, `site.yml`, and `ui-config.yml` on the same Git revision |
| Operator handoff | `.qs-factory/reports/rhdp-onboard.md`. Use the [handoff template](output-templates.md) for order settings and pilot evidence, the Dedicated recommendation, or the unresolved catalog question. |
