---
description: Resolve the quickstart named for RHDP onboarding.
---

# Resolve the onboarding target

Use the caller's `user_message`, `existing_slugs`, `is_entry_point: false` and `calling_skill`. Distinguish the requested target from a referenced example.

For a target repository URL, match the repository name or the caller's confirmed clone slug. Leave remote verification to the caller. If the slug is absent, return `error` with a message that the supplied URL needs a checkout, including when the list is empty.

For other requests, match an explicitly named target to the list, allowing unambiguous human-readable spelling. A clear match resolves with high confidence. With no named target and one candidate, return that slug with medium confidence and request confirmation. With multiple plausible candidates or an unmatched name, ask for the intended checkout. An empty list is an error and requires a quickstart checkout.

Return JSON with `resolution` (resolved, needs_user_input or error), `slug`, `confidence`, `confirm_with_user`, `question_for_user`, and `error_message`. Use null for inapplicable values. Never choose the reference port by default.
