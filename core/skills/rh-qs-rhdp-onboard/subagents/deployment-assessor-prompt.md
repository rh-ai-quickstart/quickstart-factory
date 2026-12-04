---
description: Assess FSC fit or validate an approved RHDP port design.
---

# Assess Shared FSC fit

Given the resolved repository, approved learner walkthrough and [FSC sources](../references/shared-fsc.md), inspect the existing deployment and the selected catalog variant read-only. Trace each consequential operation to the identity performing it (learner, running application, installer or provided base service), required permission, and resource scope. Cite the chart, code, and catalog evidence for the recommendation.

When given an approved spec to validate, check each validation rule and acceptance criterion against the selected provider and the current repo. Return each rule's ID, pass or blocker status, evidence, and proposed fix for any blocker. Identify warnings and any criterion whose validation lacks a concrete observation. Leave the spec unchanged.

Start with regular numbered users on one cluster. Check which data, names, URLs, access grants and external resources could collide or leak between seats. For a cluster-scoped install action, identify the base service or specific supported provisioning permission. For runtime access, trace what the application does on behalf of a learner. Broad permissions in a source chart warrant investigation. If a learner action genuinely needs cluster administration, identify the action and the independent environment each learner needs. Surface a capability of uncertain availability explicitly.

For Shared, evaluate CNV first unless the author requires another provider. Inspect the selected provider's order and base workload definitions for compute and storage, required components and their default readiness, and the credentials delivered to the order and to each seat. If an exercise depends on a component the base leaves disabled, identify supported installer setup and how readiness will be confirmed. For model access, distinguish what the provider delivers to Helm from what it delivers in seat data, and identify the operator action if manual staging is required. If an integration is unavailable, trace the effect of a substitute to the mechanism and result named in the walkthrough.

Return Shared fits, Dedicated required, or capability unknown, with reasons. For Shared, recommend one configuration grounded in the walkthrough, including order settings, integration choices, seed/reset behavior, and the seat URLs, projects, login and Showroom substitutions. Prefer values and the RHDP wrapper for deployment differences. List any needed application or ordinary chart paths with a reason, default-behavior impact, and any changed image requirements. Identify what the two seats should independently observe. For Dedicated or unknown, give the specific handoff or question. Keep credentials out of all findings.
