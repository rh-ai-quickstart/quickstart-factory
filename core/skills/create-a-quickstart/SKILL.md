---
name: create-a-quickstart
description: Build or resume a runnable Red Hat AI Quickstart from a project prompt, through implementation, verification, and a catalog README.
---

# Create a Quickstart

- Use the directory agreed in design. Open each skill when its step starts. On resume, use the existing brief, architecture, code, and last verification report to pick up at the first unfinished step. If earlier documents live elsewhere in the project, use them as inputs and save updates under `docs/`.
- **Opening design** → use [design-a-quickstart](../design-a-quickstart/SKILL.md) to settle the features, expected outputs, model placement, and OpenShift target with the user. Carry the resulting brief and architecture into implementation autonomously.
- **Initialize a new project** → after design and before Build, follow [Initialize a Quickstart](references/initialize.md) for projects started from scratch that still need their baseline. Preserve any design files and skip initialization for existing applications and projects with a baseline in place.
- **Build** → use OpenShift as the sole deployment target. Ship working features, redistributable samples, repeatable tests, and OpenShift install and removal commands.
- **Parallel work** → once interfaces are settled, give each worker its files and acceptance check. Return paths, results, and blockers. Give one agent ownership of integration and cluster writes.
- **Verify on OpenShift** → use [deploy-and-verify](../deploy-and-verify/SKILL.md). Every component needs a live functional check. Every main feature must return its expected output end to end.
- **Document** → use [document](../rh-qs-document/SKILL.md) to write the OpenShift deployment and usage instructions, then run its bundled README verifier.
- Return the project path, demo instructions, and `docs/deployment-report.md`. If cluster access is missing, record the blocked OpenShift checks. Publish to GitHub only on request.
