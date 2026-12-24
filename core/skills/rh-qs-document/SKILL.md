---
name: rh-qs-document
description: Generate a Red Hat AI Quickstart README.md for a repository — customer-facing highlights in the official ai-quickstart-template structure. Use when asked to write, regenerate, or improve the README of an AI quickstart repository (rh-ai-quickstart style).
---

# Red Hat AI Quickstart README generator

Write the front door of a Red Hat AI Quickstart: a `README.md` that sells
the use case to a customer and gets them deployed. Audience: a customer
deciding whether to deploy — never a contributor. A generated README
fails in one of four ways — **invented facts, wrong focus, unusable
deploy, wrong altitude** — every phase below exists to guard them.

Read before writing (each reference owns one concern; do not restate,
follow):
- `references/template-structure.md` — WHAT each section requires
  (sections, order, limits, TODO policy, Tags fields)
- `references/writing-style.md` — voice, narrative pattern, length budget
- `references/evidence-hunting.md` — HOW and WHERE to extract every
  section's content from the repository: search orders, grep patterns,
  decision rules, the claim ledger
- `references/drawio-svg-format.md` — HOW the generated architecture
  diagram's `.drawio.svg` is built and validated: two synchronized
  layers (visible SVG + escaped `content` model), the Red Hat logo at
  the bottom in both, the embed/validate script
- `references/example-readme.md` — example structure and tone. For the
  same Quickstart, confirm any reused facts, images and Tags against the
  target checkout.
- `references/parallel-work.md` — WHEN and HOW to fan the independent
  subtasks out to subagents (extract lanes, diagram builder, grounding
  auditor); read it only when a subagent tool is available

## Process

`Classify → Survey → Extract → Draft → Verify and fix`. Every phase ends
in a gate; a failed gate routes work backward and is never waived. A
verify failure caused by **missing evidence** returns to Extract/Survey;
one of **wording, order, or altitude** returns to Draft. Never repair a
factual gap by inventing a fact. Assume nothing exists: no shape is the
default, and every search has an "if absent, try …" continuation.

1. **Classify** — record the repo's shape(s) and install entrypoints
   before reading deeply (`evidence-hunting.md` §1–2). Gate: 3–6 lines
   naming shape(s), entrypoints, and which signal rows below apply.
2. **Survey** — the cheap→expensive sweep; build an index plus recorded
   absences, not a summary (`evidence-hunting.md` §2–3). Gate: the
   working note names the interface class, the 1–3 headline features
   (entry point + evidence path each — each a core application feature
   the repo's own docs foreground, a journey with sub-steps folded in
   and its ordered screen list, one marked main for the
   architecture-diagram trunk), and the primary deploy path.
   The interface class, once named, is binding: it decides the Usage
   surface. UI-reachable features need a screenshot per walked state
   (`evidence-hunting.md` §5). Identify the deployment for the live
   Requirements check (§6).
3. **Extract** — in dependency order, not template order: narrative/use
   case → usage artifacts → deploy paths → requirements →
   architecture/solution stack → references/tree/Tags
   (`evidence-hunting.md` §4–9). Record every finding in the claim
   ledger (§0) and reconcile conflicts once, globally (§10). When a
   subagent tool is available, run this phase as the four parallel
   extract lanes in `references/parallel-work.md` (same recipes, same
   ledger, same gate — the fan-out changes who extracts, never what is
   claimed); without one, run the lanes yourself in dependency order.
   The lead captures missing UI states after the repository sweep (§5).
   Gate: every required section has evidence or a recorded gap, every
   ledger row has a status, and every Usage artifact matches the
   Survey-recorded surface.
4. **Draft** — in `template-structure.md` order, using the ledger,
   references, and captured screens. If prose needs a fact not in the
   ledger, return to Extract. You write every sentence of prose
   yourself; the one exception is the architecture diagram, which the
   Diagram Builder subagent may build concurrently with your drafting
   from the frozen ledger (`references/parallel-work.md`) — embed it
   only after re-validating it via `references/embed_drawio.py --validate` and
   checking its labels agree with the Solution Stack. Gate: all
   required sections present; every factual claim maps to a ledger row.
5. **Verify and fix** — the final section below.

## Invariants (every repository; they outrank any score)

1. **Ground claims in evidence.** Use repository sources for commands,
   supported paths, and stated requirements. Always attempt a read-only
   Requirements check on the authorized deployment (§6). Use live
   evidence for the observed resource footprint and installed versions.
   Keep observations in the evidence. In README Requirements, list only
   resources, software and version constraints users need to install and
   run the selected profile. Omit versions where no constraint applies.
   Preserve pins, ranges, ceilings, and path scope. When live evidence
   is unavailable, record the reason, use stated values where available,
   and mark missing values `TODO: <what to fill in>`. *(Extract, Verify)*
2. **Use case first.** Title (≤64 chars), short description (≤160
   chars), Tags, and Challenge frame the end-user outcome the repo's
   runnable content delivers, not the platform or developer workflow
   it demonstrates; reuse the repo's own value framing rather than
   inventing a hotter narrative. Our solution answers the Challenge
   point-for-point: each pain it names gets its before → after
   improvement in plain user-facing terms, carrying only
   decision-relevant detail. The Solution Stack (under Technical
   details) names every component the repo's docs name, with deliberate
   defaults called out as the architecture decisions they are. In Usage,
   show each walked UI state with a screenshot. A labeled API/CLI transcript
   can supplement the images. Each walkthrough is one end-to-end journey,
   walked step by step: every step that changes the screen carries its
   artifact, sub-features that are steps inside it appear as its steps,
   never as walkthroughs of their own; a second walkthrough is earned
   only by a headline feature outside the main journey, and the same
   journey exposed on two surfaces is walked once — the second surface
   gets a cross-reference. *(Classify, Draft)*
3. **Template order.** Required sections in template order; ToC matches
   the actual sections; no top-level sections the template doesn't
   define. The architecture diagram lives under `docs/images/` relative
   to the README, with alt text: reference a suitable diagram the repo
   ships when one exists; otherwise generate a draw.io-editable SVG
   saved as `architecture-overview.drawio.svg` (escaped model XML in
   its `content` attribute, Red Hat logo at the bottom of the canvas,
   per template-structure.md and `references/drawio-svg-format.md`).
   Size the canvas to the picture — canvas from the flow, one scale for
   boxes and type, nothing below 12px — so the diagram fills its frame
   instead of floating small on an oversized canvas.
   The picture is the application solution, not the deployment graph:
   headline-feature surfaces and engines in the center, a supporting
   tool only where a feature journey crosses it, mocks/install
   machinery/plumbing out, feature sub-labels repo-verbatim only.
   During the repository survey, identify images by filename and
   documentation text. Write generated assets only under the README's
   own directory tree. *(Draft)*
4. **Keep Deploy short.** Number the steps to clone, configure required
   inputs, deploy and undeploy from the repository root. Give one quick
   check and expected result. Put other commands last. *(Extract, Draft)*
5. **Verify the shortcuts.** Trace targets to their recipes. Keep required
   setup the target leaves to the user. Link detailed configuration,
   alternative profiles and troubleshooting. Never invent a target or
   expand steps Make handles. *(Extract, Verify)*
6. **Warn before the action.** State exposure, credential handling, data
   loss, retained resources and other relevant limitations where they
   matter. Keep deployment history in the report. *(Draft)*
7. **Right altitude.** The README is the overview, not the manual: deep
   material (per-component resource tables, configuration inventories,
   patch snippets, full file trees) is linked, not inlined. Count lines;
   stay within the budget in writing-style.md (~150–250, 300 ceiling);
   the cutting order is fixed — Technical-details depth goes first
   (link the repo's doc for it), walked journeys and their per-step
   artifacts last. A README at the ceiling that keeps per-replica
   resource rows or capacity tables while dropping a walked journey has
   the priority inverted. "Summarize" has a precise meaning:
   the few knobs or limitations that change what the deploy does or the
   user can do, plus a link — a bare link is under-coverage; a full
   copy is bloat. *(Draft, Verify)*
8. **Whole-stack hardware up front.** Tell new users what to reserve
   for each profile. Round aggregate requests up to whole CPU cores
   and whole GiB of memory and storage (§6). Keep exact observations
   and cluster details in the evidence. Present derived figures as
   planning estimates. Only stated or tested minima qualify as such.
   *(Extract, Draft, Verify)*
9. **References mirror the repo.** Carry the external URLs the repo's
   own docs link — an equivalent-looking URL is still a substitution;
   never invent one. Every headline component named in the Solution
   Stack gets its product-doc or project page — a product-doc page
   beats a GitHub source mirror when the repo links both — and the
   stack and reference lists must agree. One addition: canonical Red
   Hat docs for every Red Hat platform or product the Solution Stack
   names (OpenShift, OpenShift AI, Dev Spaces, AAP, …). *(Extract,
   Draft)*
10. **Tags classify, never coin.** Industry is ONE catalog category
    (observed values: "Adopt and scale AI", "Media and IT services"),
    carried verbatim when the repo states its classification, and
    otherwise derived from the vertical the repo's own story serves
    (telecom operations, IT service desk, manufacturing supply chain →
    the matching catalog value) — "Adopt and scale AI" is the fallback
    only when no vertical is nameable; Use case phrases come from the
    repo's own capability nouns, never coined or padded; Product
    is the primary Red Hat product (a second only when load-bearing);
    Partner only for a named third-party partner. Title and Description
    match the H1 and short description character-for-character, written
    last. *(Extract, Draft)*

## Signals → obligations (apply when the repo has the shape)

| Signal | Obligation |
|---|---|
| Values overlays or install profiles | Read each; scope figures and defaults to the path that uses them, never flattening one overlay's default into a universal claim. |
| Subcharts vendored as packaged archives (`*.tgz`) | Inspect their defaults (unpack or read with `tar`) before claiming a component sets no resource requests; quote repo-stated figures scoped to their path, TODO the values nobody states. |
| A model is involved | State the default, required inputs and GPU needs. Summarize or link other supported options. |
| Repo ships mocks or demo modes | Label sample data and simulated integrations. Point to the changes needed for real services. |
| Runnable demo content or a UI surface exists (notebook, demo script, sample conversation, deployed screens) | It carries the headline. Usage walks the primary interaction end-to-end with the expected outcome, state reset, and one visibly different alternative based on the repo's material. The Survey interface class decides the surface. For a UI journey, reuse matching screenshots and capture missing states (`evidence-hunting.md` §5). A labeled `curl`/CLI transcript can supplement those screens. Sub-features appear as steps of the journey. |
| Dedicated guides, optional workflows or troubleshooting exist | Link the relevant guide with a short explanation of when to use it. Keep optional tasks out of the default installation. |
| Several of the repo's own guides | Close with a consolidated Documentation table folded into References; repo-linked demo videos or blog posts supplement the Usage walkthrough, they never replace it. |
| CI or version-check targets pin tool versions | Include a pin only if the user’s install or runtime requires it. |

## Parallel work (when subagents are available)

The Process above is the spec. When your runtime provides a subagent/Task
tool, the independent, mechanically checkable subtasks may fan out to
subagents; when it does not, run every phase yourself exactly as written —
the gates, ledger, and outputs are identical either way. Parallelism is an
acceleration, never a dependency: no gate may depend on a helper having run,
and a failed or empty lane is re-run inline, never drafted around.

You are the single author of the README. Subagents gather evidence, render
the diagram, and audit; they never write README prose, never edit the ledger,
never resolve a conflict, and never spawn subagents of their own. Only you
write `README.md`, the merged ledger, and the survey note.

| Phase | What may run concurrently |
|---|---|
| Classify, Survey | Nothing — the interface class, headline features, and primary deploy path are the binding contract every subagent receives. |
| Extract | Four extract lanes (one subagent each), launched together after the Survey gate: L1 narrative+Tags (§4), L2 usage (§5), L3 requirements+deploy (§6–7), L4 architecture+stack+references+tree (§8–9). Each writes one findings file of §0 ledger rows; none reads another lane's findings. |
| Ledger merge, reconciliation (§10) | Nothing — one brain resolves every CONFLICT once, globally. |
| Draft | You draft all prose; the Diagram Builder subagent may run concurrently from the frozen ledger. |
| Verify and fix | You run your grounding pass and `check.py`; the read-only Grounding Auditor may run concurrently as an independent second pass. |

Follow `references/parallel-work.md` for the lane map, the verbatim subagent
prompts (paste the Survey gate note into each, unchanged — a lane never
re-derives a binding decision), the merge protocol (union → dedupe → §10
reconcile → spot-check ≥3 STATED rows per lane against their cited
`path:line` before drafting), and the fallback rules. Keep the evaluation's
isolation safeguards.


## Verify and fix (mandatory before returning)

A draft is not the deliverable until it passes the machine check. The
bundled `rh-qs-verify` verifier (this skill's `verify/` directory) turns
the template's restrictions into 32 scored rules (T01–T32, 0–10 each,
weighted overall); `check.py` is its deterministic, always-available
form.

0. **Grounding pass first** — walk every factual sentence back through
   the claim ledger: sentence → ledger row → source file or saved live
   evidence. Check the deployment scope, arithmetic, and minimum versus
   observed labels for Requirements. Any unmatched claim becomes a
   policy TODO or is deleted. Re-check commands,
   unsubstituted placeholders, versions, URLs, paths, images (a
   generated `.drawio.svg` exists under the README's `docs/images/`,
   re-validates via `references/embed_drawio.py --validate`, and prints
   `LAYOUT: ok (proportions)`), and Usage
   artifact types (a UI feature shown in the UI, not a `curl`
   transcript), walkthrough count (one journey per walkthrough — no
   sub-feature of a journey walked separately, no journey walked twice
   on two surfaces), and per-step coverage (each UI step that changes the
   screen has a matching screenshot). Preview each final walkthrough
   screenshot using the visual gate in `evidence-hunting.md` §5. Report
   blocked captures in the handoff.
   Two more grounding controls: a claim that characterizes an artifact
   ("the guide shows X", "the notebook builds Y") stands only after
   reading that artifact end-to-end — never from its filename or a
   doc's summary of it; and a list enumerated from code comes from the
   literal itself, honoring exclusion comments (a name commented out
   beside a tuple is not in the tuple).
   `check.py` cannot see the repository or the cluster. When a subagent
   tool is available, launch the
   read-only Grounding Auditor from `references/parallel-work.md` now,
   concurrently with this pass and the checker: it repeats the walk from
   a fresh context. Its findings are pointers, not facts — re-open every
   source it disputes yourself; your own pass remains mandatory either
   way.

1. **Run the live checker** on the README you wrote:

   ```bash
   python3 <skill-dir>/verify/check.py <README-path> -o <README-dir>/verify-report.json
   ```

   `<skill-dir>` is the directory this SKILL.md lives in (you read the
   skill from there). If the README's directory is not writable, drop
   `-o` and read the JSON from stdout. The report has one entry per
   restriction: `score`, `evidence`, `rationale`, `applicable`.

2. **Fix every rejection.** An applicable restriction scoring below 8
   is a defect: read its `evidence` and `rationale`, look the
   restriction up in `<skill-dir>/verify/references/checklist.md` for its
   intent, and fix the README to genuinely satisfy it — the template
   rules in `references/template-structure.md` say how. Then re-run
   the checker on the updated README.

3. **Stop when** every applicable restriction scores ≥ 8 and the
   overall is ≥ 8.5, or after 3 fix iterations — whichever comes
   first. `applicable: false` entries are correct N/As: never add a
   section or content just to make a CONDITIONAL restriction apply.

4. **Never game the checker.** It measures form. Invariant 1 relies on
   the grounding pass and must never be sacrificed for a score.
   A fix that would invent a fact, loosen a pin, or keyword-stuff a
   phrase to trip a heuristic is forbidden. When a low score can only
   be raised by violating an invariant, keep the README truthful,
   accept the score, and report the restriction and why in your final
   notes.

5. **Fallback** when `check.py` cannot run (no python3, or the script
   errors): follow the verifier's agent instructions instead — read
   `<skill-dir>/verify/AGENT.md` and score your README against its
   checklist — then apply steps 2–4 to that score.

The machine check cannot verify factual grounding — before returning,
re-read the Invariants above and confirm the README honors them; they
outrank any score.

## Pipeline checkpoint

Run the checkpoint:

```bash
python3 core/flow/pipeline-checkpoint.py --skill-name rh-qs-document --qs-name {qs-name}
```
Print the dashboard link to the user:
"Pipeline dashboard updated — track progress at [dashboard.md](.rhoai-qs/{qs-name}/.qs-factory/flow/dashboard.md)"
