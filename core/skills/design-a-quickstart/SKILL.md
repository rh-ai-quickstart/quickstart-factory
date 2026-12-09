---
name: design-a-quickstart
description: Design a Red Hat AI Quickstart that solves the problem in a project prompt or existing brief. Choose task-specific ML practices and live checks, and integrate at least one OpenShift AI component.
---

# Design a Quickstart

## Define the problem and solution

- Make the problem in the user's prompt the primary goal. Agree on who has the problem, what they need to accomplish, and what result will show that the Quickstart solves it.
- Design the shortest complete workflow that solves that problem on OpenShift. Give each component a role in the user's workflow.
- Prefer a UI that lets the user run a representative sample, provide their own input when relevant, and inspect the result. Show sources, extracted fields, or action status when they help the user verify the result. Use an API or CLI as the primary interface when that fits the intended workflow.
- Use the opening conversation to settle the user's task, which sample data can ship, model placement, and the OpenShift cluster, namespace and profile. Record context and Secret names where needed. Keep credentials out of the brief.
- Trace each main feature from a representative input through the AI operation to the output the user should see. For generated answers, specify what a correct answer must contain or cite.
- When the user asks for a coverage survey, save candidate use cases and sources to `reports/gap-analysis-<date>.md` in the caller's workspace and wait for an idea selection before scaffolding. [Red Hat AI catalog](https://docs.redhat.com/en/learn/ai-quickstarts)

## Record the project brief

- Agree on the project directory and whether this is a new or existing project. Use the requested directory or default new projects to `quickstarts/<project-name>/` in the caller's workspace (for example, `quickstarts/invoice-reviewer/`). Resume an identified project in place from its existing brief and design. Resolve an unfamiliar occupied destination before writing.
- Write the problem, success criteria, agreed journey, feature checks, constraints and non-goals in `docs/project-brief.md`. Use that brief to make the remaining design choices autonomously.

## Choose the demo data

- When sample data helps demonstrate the workflow and the user allows public examples, use `HF_TOKEN` from the environment or the local Hugging Face login to search for real-world data that matches the task. Follow [Hugging Face demo datasets](references/hugging-face-datasets.md) to select a source and plan a small, reproducible subset. Honor user-provided and synthetic-only data requirements.
- Record the selected dataset and subset plan in the brief. Hand off a sample that the build can reproduce and use for its live feature checks, with representative inputs and expected results for each main feature.

## Design for ML quality

- Start with the simplest viable model or workflow. Keep representative evaluation cases separate from tuning examples and include a failure case that matters to the user.
- Match the quality check to the task. Compare extracted fields with labeled values, measure classification errors that affect decisions, and verify the resulting state for tool actions.
- For generated answers, ship and run a test against the deployed app using a sample with a known answer. Check the facts, values or citations the user relies on.
- Add practices such as retrieval, reranking, tool calls, or fine-tuning when they address a specific failure. Compare quality and latency against the baseline.
- Before presenting consequential model output as verified or acting on it, check its claims and coverage of required constraints against the source. Flag unverified results and pause dependent actions for review. Test missing evidence, invalid output and low confidence alongside success on OpenShift.
- When a stage or refresh fails, keep independently usable results visible. Show what failed or became stale and retry only the failed work where safe. Test a failure after a usable result, then verify recovery.

## Choose the components

- Before choosing the stack, launch a read-only subagent with the agreed brief, target cluster profile, OpenShift AI release if known, and the resolved path to [OpenShift AI components](references/openshift-ai-components.md). Have it read the guide and recommend components with their workflow role, benefit, and prerequisites.
- Wait for the recommendations. Use at least one OpenShift AI component in the Quickstart workflow within the agreed deployment constraints. Use [Component options](references/component-options.md) for the remaining stack and chart choices.
- Every Quickstart with a browser UI must deploy an HTTPS OpenShift Route for that UI. Record the Route, its target Service, and any authentication requirements in `docs/architecture.yaml`.

## Review and hand off

- Record the subagent's recommendations in `docs/architecture.yaml` and why each was adopted or deferred.
- Save `docs/architecture.yaml`. Record the ML choices and their expected effect on solution quality, the deployment trade-off, data and credential boundaries, and each component's `role`, `technology` and `delivery` (existing service, pinned chart, platform feature or application code).
- Give each component a live OpenShift functional check and expected result. Test every main feature end to end through the intended interface. Use a representative input and expected result for each branch where rules or evidence change the outcome.
- Ship a runnable test that performs one representative task through the deployed app's primary interface (browser, IDE, API, or CLI) and checks the expected result or state change.
- For a Quickstart with a UI, run the live UI checks through the deployed Route, including any required sign-in.
