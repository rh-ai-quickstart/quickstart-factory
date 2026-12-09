# RHDP onboarding subagents

| Prompt | Phase and purpose | Input | Output |
| --- | --- | --- | --- |
| [Slug resolver](validation-skill-prompt.md) | 0, isolate target selection from reference examples | Request and checkout names | Resolved slug or clarification |
| [Deployment assessor](deployment-assessor-prompt.md) | 2, assess fit or validate the approved design | Repo and current walkthrough for fit, approved spec for validation | Fit recommendation and author choices, or design validation findings |
| [Shared port implementer](shared-port-prompt.md) | 3, implement the chart and approved source changes independently of guide edits | Repo and approved spec | Working port, render checks, actual seat attributes, and publication steps |
| [Showroom author](showroom-author-prompt.md) | 3, keep workshop authoring and its content review out of the deployment assignment | Repo, approved walkthrough and seat inputs | Guide files, content review, and preview build inputs |
