---
name: blog-writer
description: Generate blog post drafts for completed AI Quickstarts. Use when announcing new quickstarts to Red Hat audience.
---

# blog-writer

## Purpose

Generate blog post drafts for completed AI Quickstarts. Drafts require review before publication.

## Workflow

1. **Identify candidate:** Use the supplied implementation repo or open the [contribution issue](https://github.com/rh-ai-quickstart/ai-quickstart-contrib/issues). Given an issue number, run `gh issue view ISSUE_NUMBER --repo rh-ai-quickstart/ai-quickstart-contrib --comments` to find links in the discussion.
2. **Gather context:** Read the implementation repo's README and code to understand what the quickstart does, its architecture, and how to run it.
3. **Study reference examples:** Open the sources in [references/blog-examples.md](references/blog-examples.md) for their structure, tone, and business framing.
4. **Draft the blog post:** Use the format and template below.

Issues with an implementation repo linked in the comments are prime candidates for blog posts — the quickstart is being built or is already done.

## Blog Format Selection

Choose format based on quickstart type:
- **Standard announcement:** Use template (Hook, What It Does, How It Works, Get Started, What's Next, CTA)
- **Technical deep-dive:** Add architecture diagram, code snippets
- **Use case spotlight:** Emphasize industry and outcome

## Standard Links

Include in every blog post:
- **Catalog:** https://docs.redhat.com/en/learn/ai-quickstarts
- **Repository:** Link to the quickstart's implementation GitHub repo
- **Contrib:** https://github.com/rh-ai-quickstart/ai-quickstart-contrib

## Output

Create `.blog-drafts/<quickstart-slug>-YYYY-MM-DD.md` in the caller's workspace. Keep the draft outside any nested Quickstart repository and leave it untracked for review.

## References

- **Template:** [assets/blog-template.md](assets/blog-template.md)
- **Messaging:** [references/messaging-guidelines.md](references/messaging-guidelines.md)
- **Examples:** [references/blog-examples.md](references/blog-examples.md)
