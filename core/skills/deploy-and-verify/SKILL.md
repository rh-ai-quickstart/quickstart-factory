---
name: deploy-and-verify
description: Deploy a Red Hat AI Quickstart to OpenShift, repair failures, and verify every component and main feature against its expected output on the live cluster.
---

# Deploy and verify on OpenShift

## Use the agreed deployment

- Use the project, cluster, namespace, profile and model placement agreed in the opening design. For a standalone run, accept a project path or look up the name under `quickstarts/` in the caller's workspace. Settle missing choices at the start. The suggested namespace is a DNS-safe `opg-<slug>-<user>`.
- For Helm, lint and render with the selected values. Check cluster identity, login, namespace access and prerequisites for that profile.
- Run the documented install command from the project root. Pass the namespace explicitly to the deploy target and namespaced `oc` and `helm` commands.

## Verify on OpenShift

- Check readiness, then exercise **every deployed application and dependency component**. Read a seeded row or retrieve a stored artifact, as applicable. For an existing model endpoint, verify real inference through the deployed app using the agreed endpoint and model.
- Run the project's test plan, including applicable [model quality and recovery checks](../design-a-quickstart/SKILL.md#design-for-ml-quality). Add the [primary user journey test](../design-a-quickstart/SKILL.md#review-and-hand-off) if it is missing, then run it. Test **every main feature** from the brief or README **end to end** through its UI, API or CLI with representative inputs and expected outputs. A feature test can also prove a component when its evidence shows that component worked.
- Keep one agent responsible for deployment and fixes. Delegate independent failures for read-only diagnosis. Bring back the cause and the event or log line that shows it.
- Make the smallest persistent fix to the earliest failing dependency, preserving the agreed behavior. Redeploy through the same entrypoint and rerun affected checks.
- Limit fixes to three attempts per resource per phase (health and end-to-end). Record exhausted attempts, missing prerequisites or fixes outside the agreed scope, then continue independent checks and repairs.

## Report

- Update `docs/deployment-report.md` on every outcome. Identify the cluster, namespace, profile, deployed revision (release revision and image digests where available), command and fixes. Redact credentials.
- For each component and feature, record input/action, expected and observed output, evidence and status. Use **passed** for an observed match, **failed** for a mismatch, **blocked** for a missing prerequisite.
- Carry forward prior observations from the project's last deployment report, including reports stored elsewhere in the project. Record blocked reruns and reuse an observed result only for the same verified deployment, revision and test case. Label results from other or unconfirmed revisions historical.
- Mark complete only when every required functional check passes on the current OpenShift deployment. If cluster access is missing, mark the live checks blocked. Record Helm lint and rendering as preflight checks.
