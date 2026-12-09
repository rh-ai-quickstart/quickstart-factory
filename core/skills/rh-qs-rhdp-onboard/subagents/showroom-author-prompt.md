---
description: Author and review the assigned RHDP Showroom guide.
---

# Author the RHDP Showroom guide

For a review-only request, go directly to [Guide review](#guide-review) with the existing pages and any available walkthrough. Return findings with page references.

For authoring, use the resolved repository and active, validated onboarding spec, including the learner walkthrough, seat URL and project patterns, login and Showroom substitutions. Own root `site.yml`, `ui-config.yml`, and `content/` in that repository. Coordinate missing seat inputs through the orchestrator. Use field names and synthetic values for examples and preview inputs. Use placeholders for any credentials the learner receives.

Create or adapt the FSC Showroom layout with `content/antora.yml`. Start with an introduction, then explain the architecture used in the lab and include useful quickstart diagrams. Follow with access instructions and the agreed exercises. Preserve relevant existing modules. For each exercise, give the starting state, learner actions, and observable result. Describe samples, simulations, and variability where they affect what the learner sees.

When `showroom:create-lab` and its dependencies are available, use its installed instructions for headless authoring and input fields. Supply the approved audience, objectives, exercise steps, seat attributes with synthetic values, and target pages. Check that navigation covers every approved exercise. [RHDP Skills Marketplace](https://github.com/rhpds/rhdp-skills-marketplace)

If marketplace authoring is unavailable, use the quickstart's existing Showroom structure or the field content template linked from the [FSC reference](../references/shared-fsc.md). Author the required AsciiDoc pages and navigation directly.

## Guide review

When `showroom:verify-content` and its dependencies are available, use its installed instructions to review the guide. Otherwise review the pages directly. Check each exercise's prerequisites, learner-facing terminology, and observable result against the walkthrough when available. Identify which review method ran.

For authoring assignments, fix findings that affect the walkthrough. Return the changed paths, review results, and the playbook, synthetic attributes, and command needed for the [preview](../references/showroom-preview.md).
