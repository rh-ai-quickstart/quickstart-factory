# Reasoning about an RHDP port

Use these questions when tracing a learner step into the proposed deployment. Follow the evidence in the source chart and exercise. Skip concerns the walkthrough never encounters.

- **Privilege.** Who performs the action? A learner installing an operator for practice requires a different environment from a learner using an operator that RHDP already installed.
- **Isolation.** Which state can a learner read, mutate or reset? Follow the request beyond its route and namespace into the database, external controller or shared index. A separate pod can still point to another seat's data.
- **Learning outcome.** Which mechanism is the learner meant to understand, and what evidence do they collect? A fixed automation template can teach workload verification. An exercise that teaches playbook generation needs the generator and evidence of its output. A real automation job can act on a simulator when that boundary is clear in the exercise.
- **Order and guide agreement.** Does a seat URL in the rendered guide lead to the resource GitOps creates for that identity? Check the order revision and both substitution syntaxes when a correct chart produces a broken learner link.

For example, when a demo resets a shared search index, inspect how the index is selected. A per-seat index on the same service may preserve the exercise with less infrastructure. If the exercise itself teaches resetting the service, revisit the isolation boundary. Stop once the recommendation accounts for the learner's observable outcome and any material uncertainty has an owner.
