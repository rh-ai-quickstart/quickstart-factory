---
description: Assess FSC fit or validate an approved RHDP port design.
---

# Assess Shared FSC fit

Use the current learner walkthrough, repository and [FSC contract](../references/shared-fsc.md). Work read-only. Check the parts of the deployment and catalog that affect the exercises. Start with regular numbered learners on one cluster and prefer CNV when it supports the plan. Trace consequential actions to whoever performs them and the permissions they need. Follow writable state, identities and external resources far enough to establish how seats can be isolated. Use chart, code or catalog evidence for claims that affect fit.

When a needed capability is absent or disabled in the base, look for a supported [GitOps extension](../references/shared-fsc.md#gitops-extensions), such as configuring an existing service, deploying a child Application, or running a bootstrap job. Identify the installer and required permissions, the scope of setup, and a readiness signal. For model access, consider FSC-provided LiteMaaS when it fits the exercise and check how the chosen integration gets its credentials.

Return **Shared fits**, **Dedicated required**, or **capability unknown** with reasons. Include one recommended configuration and ask the orchestrator to bring consequential choices to the author, including what a feasible alternative would change for learners or the operator. For Shared, identify relevant order settings, GitOps setup, seat access and any application or standard chart edits. Identify what the two seats should independently observe. If a missing fact could change the fit decision, give the specific author or RHDP question that resolves it. Keep credentials out of findings.

## Validate the design

When given an approved spec, validate its design rules against the selected order and existing repo. Check that the acceptance criteria have verification methods. A blocker is an unresolved issue that could make the design infeasible or prevent it from meeting the learner objective or seat isolation. Examples include a necessary installer permission with no confirmed provisioning path, writable state with no workable isolation, or a required learner action the design cannot support.

Verify provider inputs and dependencies the design relies on. For example, check that the order supplies `user.count` and the plan explains how to derive seat identities. Confirm the actual mapping with render tests after implementation. Mark live readiness and learner outcomes pending for the pilot when the provisioning path is supported.

Return the design rule IDs, statuses, and evidence. For each blocker, state what design assumption fails and what would resolve it. Record other findings as warnings or post-implementation checks. Leave the spec unchanged.
