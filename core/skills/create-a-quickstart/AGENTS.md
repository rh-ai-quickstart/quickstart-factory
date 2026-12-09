# Quickstart Skillset

The Quickstart Skillset turns a project prompt into a Red Hat AI Quickstart. Start with [create-a-quickstart](SKILL.md).

## Working on the plugin

- Keep routing in the entrypoint. [design-a-quickstart](../design-a-quickstart/SKILL.md) owns the brief and architecture. [deploy-and-verify](../deploy-and-verify/SKILL.md) owns live OpenShift checks and repairs. Use relative links between skills so they resolve in a staged bundle.
- Keep design questions in the opening conversation. The project prompt determines model placement. After design, build and test autonomously against the agreed OpenShift target.
- Write short bullets for choices a maintainer would make differently without the skill. Link to upstream charts and product docs for details that change by release.
- Delegate independent research, implementation, or verification with a bounded question and explicit paths. Return the finding and its evidence. Give one agent ownership of each edit or deployment.
- Use the caller's requested directory or create new projects under `quickstarts/<project-name>/` in the caller's workspace. Keep the project brief, architecture, and deployment report in the Quickstart's `docs/` directory. Keep `do-not-touch/` outside plugin discovery.

## Checking a change

- Resolve every route from the skill directory. Test a fresh project prompt and a resume from an existing project.
- Trace each requested main feature from its sample and expected output to its end-to-end test. Trace each deployed component to a functional check.
- A generated Quickstart is complete when the application runs on OpenShift and both sets of checks pass there. Keep the cluster, namespace, selected profile, and expected and observed results in the project's deploy report.
