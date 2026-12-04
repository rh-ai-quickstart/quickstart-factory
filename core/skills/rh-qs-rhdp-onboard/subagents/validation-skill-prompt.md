---
description: Resolve the quickstart named for RHDP onboarding.
---

# Resolve the onboarding target

Use the caller's `user_message`, `existing_slugs`, `is_entry_point: false` and `calling_skill`. When the caller confirms the slug of a checkout it just cloned for the requested URL, resolve that slug if it appears in the list. Otherwise match an explicitly named target to the list, allowing unambiguous human-readable spelling. For a repository URL, use its repository name as a candidate slug and leave remote verification to the orchestrator. Distinguish the target from a referenced example. A clear match resolves with high confidence. With no named target and one candidate, return that slug with medium confidence and request confirmation. With multiple candidates or an unmatched name, ask for the intended checkout. An empty list is an error and requires a quickstart checkout.

Return JSON with `resolution` (resolved, needs_user_input or error), `slug`, `confidence`, `confirm_with_user`, `question_for_user`, and `error_message`. Use null for inapplicable values. Never choose the reference port by default.
