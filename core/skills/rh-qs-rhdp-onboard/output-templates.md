# Operator recipe and handoff

Keep the operator report at `.qs-factory/reports/rhdp-onboard.md` in the quickstart checkout. Return the order settings directly to the operator as well. Update the same report when pilot evidence arrives.

## Shared pilot

| Order setting | Value to provide |
| --- | --- |
| Catalog item | Field Sourced Content – OpenShift (Shared Clusters) |
| Provider, cluster configuration, base workloads | Concrete selections from the approved configuration |
| User Count | 2 for the pilot. Operator selects the count for subsequent orders. |
| Existing GitOps Repo? | Yes, with the repository's fetchable URL |
| GitOps revision and path | Exact published revision containing the verified port, and `deploy/rhdp` |
| Deploy Showroom? | Yes, using the same repository and revision |
| Repository and image access | Verify access for GitOps, Showroom, and any child repo, automation project or image consumer the port requires. Record the credential reference for each private source. For Showroom, use the catalog's read-only credential and confirm it will remain valid through retirement. |
| Optional services and setup | Exact model/service selections, credential delivery or staging, and base readiness steps the operator needs. Record only secret references. |

Give the operator short pilot instructions based on the approved walkthrough. For each acceptance criterion, record its ID, pass/fail/pending status, and the command and result or the learner action and observation. Distinguish local results, remote revision availability, Showroom review/build, and live pilot evidence. Record pending items with the next action and owner.

## Dedicated handoff or unresolved capability

Give the approved learner step, the actor and permission or resource it requires, the effect on another seat, and the evidence behind the decision. For a Dedicated handoff, identify the Dedicated item and required isolation. For an unknown, state the exact question the RHDP operator can resolve. Include a Shared alternative only when it preserves the objective or the author can make an informed change to it.
