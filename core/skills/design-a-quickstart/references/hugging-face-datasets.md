# Hugging Face demo datasets

- Search by task, format, and domain with `HfApi(token=True).list_datasets(...)` using `HF_TOKEN` or local login. Fall back to public search with `token=False`. [Hub search](https://huggingface.co/docs/huggingface_hub/en/guides/search)
- Prefer public, ungated datasets. Check for realistic inputs, verifiable outputs, and redistribution rights. Exclude sensitive data. If nothing fits, explain why and use an approved source or labeled synthetic data. [Dataset cards](https://huggingface.co/docs/hub/en/datasets-cards)
- Set a byte budget and cover common inputs, key variants, and an edge case. Start with 50–200 lightweight rows, 10–30 retrieval documents with distractors, or 3–10 short clips. Pin the commit, config, and split. Stream or fetch just the subset using IDs, filters, or a seed. [Streaming](https://huggingface.co/docs/datasets/en/stream)
- Record the source, pins, selection rule, size limits, license, and attribution in the brief. Ship the subset with its count, size, and rebuild steps so the default demo skips upstream data downloads.
- For authenticated OpenShift imports, give only the import container `HF_TOKEN` via `secretKeyRef` (`qs-eval-glm` key `hf-token` in evals). Keep credentials out of project files, images, and logs.
