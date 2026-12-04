---
name: rh-qs-rhdp-onboard
description: Onboard an existing OpenShift AI quickstart to Red Hat Demo Platform (RHDP). Use for Shared Field Sourced Content (FSC) seat deployments, learner Showroom labs, pilot orders, or assessing whether the learner workflow requires Dedicated FSC.
argument-hint: "[quickstart name or repository URL]"
---

# Onboard a quickstart to RHDP

## Goal

Turn a working OpenShift quickstart into a hands-on lab that an operator can order through the existing Shared FSC catalog item. The author approves the learner walkthrough first, then the deployment configuration that supports it. When the walkthrough requires a dedicated cluster per learner, deliver a Dedicated FSC handoff.

Stop at the requested deliverable for assessment-only, guide review, or pilot follow-up requests. Use the relevant saved decisions when available.

## Inputs

- The target quickstart's name or repository URL. Work from its checkout under `.rhoai-qs/<slug>/`. Both external and Factory-built quickstarts are supported. Factory pipeline history is optional.
- The existing demo, deployment instructions, and any walkthrough already approved by the author. Use these to infer the learner activity.

## Workflow

Continue in one session while approvals and test inputs are available. If work pauses for approval, publication, or an operator check, save the [resume details](output-templates.md#resuming-work) in the operator record before handing off.

### Phase 0 — Resolve the target and restore saved state

From the Factory root, run `ls -1 .rhoai-qs/`. Give the complete list, the request, `is_entry_point: false`, and this skill name to the [slug resolver](subagents/validation-skill-prompt.md) before reading a quickstart. Honor its confirmation or disambiguation result. When the request gives a repository URL, check that any matched directory is its own Git root and has that repository as a remote. If it needs a checkout, clone it under an unused slug, then rerun resolution with the updated list and the confirmed clone slug. Work relative to the resolved quickstart from here.

On resume, read `.qs-factory/pipeline/rhdp-onboard-spec.yaml`, its refined version, and `.qs-factory/reports/rhdp-onboard.md` when present. Use the latest approved and validated spec that applies to the current checkout. Reuse checks only when the tested inputs still match. Rerun the affected checks if uncommitted inputs changed or their prior content cannot be established. Resume at the first unfinished step.

### Phase 1 — Agree on the learner walkthrough

Read the quickstart's working demo, deployment instructions, and relevant code. Propose a short sequence in the learner's voice. For each step give the action, observable result, and any essential starting state or access. Identify the mechanisms the learner must observe or use and where sample inputs, simulated targets, or substitute integrations would preserve the objective. If the author has already approved a walkthrough, use it. Otherwise get their approval. Class size belongs to the order form.

Save the approved steps and `approved: true` under `components.walkthrough` in `.qs-factory/pipeline/rhdp-onboard-spec.yaml` using the [spec template](spec-template.md) **before assessing fit or proposing deployment**.

### Phase 2 — Assess FSC fit and agree on the deployment

Give the approved walkthrough and repository to the [deployment assessor](subagents/deployment-assessor-prompt.md). Use its evidence and the [reasoning guardrails](reasoning-guardrails.md) to choose a route. Record the result and evidence under `components.fit` in the same spec before continuing, returning a Dedicated handoff, or pausing for a catalog answer.

If a substitute changes a mechanism the learner is meant to observe, find a deployment option that supports it or return to Phase 1 for approval of a revised exercise.

- **Shared fits.** Present one concrete configuration. Prefer CNV over AWS when the verified CNV variant supports the approved exercises. Tie each consequential choice to a learner step. Cover the order settings, base services, private seat resources, shared resources, identity, model access, real and simulated interactions, and seed/reset behavior as applicable.
- **Dedicated required.** Return the [Dedicated handoff](output-templates.md#dedicated-handoff-or-unresolved-capability) when the learner needs a separate cluster or a required capability is verified only on Dedicated. If a change could preserve the learning objective on Shared, let the author choose whether to revise the walkthrough. End the Dedicated branch at the handoff.
- **Capability unknown.** Identify the exact operation, actor, and missing catalog evidence. Resolve it against the provider's order definition or ask the specific RHDP question. Keep the design pending while a material capability remains unverified.

Add the proposed Shared configuration to the same spec. Record seat URL and project patterns, the login flow, Showroom substitutions, and acceptance criteria with how each will be verified. Use synthetic examples or secret references for credential-bearing inputs in the spec, guide, previews, fixtures, and report. Before editing any application code or standard deployment charts, show the author the paths, why the RHDP wrapper needs each change, the impact on ordinary deployments, and any image rebuilds. Obtain approval of the design and any criteria that require author judgment before implementation.

Ask the [deployment assessor](subagents/deployment-assessor-prompt.md) in a fresh task to validate the approved spec against its rules and the selected provider's inputs. Resolve blockers in `rhdp-onboard-spec-refined.yaml` beside the original. If a refinement affects an approved decision or expands scope, get approval before revalidating. Start implementation only when the active spec is approved and validated. Report any unresolved blockers after two refinement attempts. Apply the same approval rule to later scope or decision changes, and tell the author about any additional application or standard chart edit before making it.

### Phase 3 — Implement the Shared port and workshop

Give the active, validated spec path and repository path to the [port implementer](subagents/shared-port-prompt.md), who owns the chart, deployment checks, and approved application changes. Use the [FSC reference](references/shared-fsc.md) for the order contract and reference port.

For pending guide authoring or content review, check whether the required Showroom skills and their supporting prompts and rules are available. If installation would help, offer the exact plugin or skills and installation target from the [RHDP Skills Marketplace](https://github.com/rhpds/rhdp-skills-marketplace). Recheck the dependencies after installation. The author prompt provides a local workflow for clients without the complete plugin.

Give available guide work to the [Showroom author](subagents/showroom-author-prompt.md) with the same inputs. The author owns root `site.yml`, `ui-config.yml`, and `content/`. Run both assignments in parallel when the seat URLs, projects, login, and exercise behavior are settled. If the port must establish any of those details first, wait for that part of its result before drafting the affected exercises. Reconcile both outputs against the same spec before integration checks. Keep the guide in the same quickstart repository and on the same ordered revision as the port.

### Phase 4 — Verify the port and pilot the lab

#### Local verification

Run the existing deployment checks and the one-seat and two-seat render checks with synthetic catalog inputs. Inspect both users' rendered resources and access. Use supported Helm/Makefile checks under `rh-qs-secure`. Direct `oc`, `kubectl`, and cluster API calls are outside this workflow.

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
