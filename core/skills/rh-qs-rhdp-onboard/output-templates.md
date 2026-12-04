# Operator recipe and handoff

Keep the resumable operator record at `.qs-factory/reports/rhdp-onboard.md` in the quickstart checkout. Return the order settings directly to the operator as well. Update the same record when pilot evidence arrives.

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

For each acceptance criterion, record its ID, pass/fail/pending status, and the command and result or the learner action and observation. Distinguish local results, remote revision availability, Showroom review/build, and live pilot evidence. Record pending items with the next action and owner. Use a short lab-specific pilot instruction, for example “Open each learner's assigned guide, upload a document and retrieve its matching passage in that seat.”

## Resuming work

- Checkout path, branch, and commit. For uncommitted work, record the relevant changed paths and where to recover them if the checkout is temporary. Save a fingerprint of any uncommitted inputs needed to reuse test evidence, or identify the checks to rerun.
- Path to the active spec with the approved walkthrough and deployment decisions. Note any changed seat patterns or attribute names and any decision awaiting approval. Record credential references and synthetic seat examples only.
- Completed checks and their evidence. Include the rendered Showroom review link and its build inputs when available.
- First pending action and owner. For publication, include the exact Git ref, rebuilt image coordinates or steps still needed, and any remaining operator setup.

## Dedicated handoff or unresolved capability

Give the approved learner step, the actor and permission or resource it requires, the effect on another seat, and the evidence behind the decision. For a Dedicated handoff, identify the Dedicated item and required isolation. For an unknown, state the exact question the RHDP operator can resolve. Include a Shared alternative only when it preserves the objective or the author can make an informed change to it.
