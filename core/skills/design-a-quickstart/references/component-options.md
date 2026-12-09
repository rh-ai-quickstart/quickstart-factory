# Component options

## Check the target cluster

- Reuse services on the target cluster. Before writing custom manifests, check the matching chart's version, values and prerequisites. Verify capabilities for the target release and flag Technology Preview or Developer Preview dependencies. [Quickstart architecture charts](https://github.com/rh-ai-quickstart/ai-architecture-charts) · [OpenShift AI documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed)
- For an existing endpoint, check model capabilities and data access. For in-cluster serving, record the model, runtime and hardware prerequisites.

## Stack defaults and charts

- Browser UI → React 19, TypeScript, Vite. Add TanStack Router for navigation or Query for server state.
- Python API → FastAPI, Python 3.12+, uv, Pydantic v2.
- Relational persistence → PostgreSQL with SQLAlchemy 2 async. Similarity search → pgvector. The [pgvector chart](https://github.com/rh-ai-quickstart/ai-architecture-charts/tree/main/pgvector) deploys PostgreSQL with the vector extension.
- In-cluster LLM → vLLM via the [LLM Service chart](https://github.com/rh-ai-quickstart/ai-architecture-charts/tree/main/llm-service).
- Add orchestration for the tool or provider APIs the demo uses. For a separate orchestration service, see the [OGX chart](https://github.com/rh-ai-quickstart/ai-architecture-charts/tree/main/ogx-ai).
- S3 buckets → [S4](https://github.com/rh-aiservices-bu/s4). Reuse S4 on the target cluster or deploy it with persistent storage using the [AWS Compatible Storage chart](https://github.com/rh-ai-quickstart/ai-architecture-charts/tree/main/aws-compatible-storage). Verify that the deployed app can write an object to its bucket and read back the expected contents.
- For projects spanning JavaScript and Python packages, prefer Turborepo with pnpm and uv.

## Model-serving examples

- Review summarization can use a separately deployed model. Check the endpoint format the application expects. [Product recommender deployment](https://github.com/rh-ai-quickstart/product-recommender-system#deploy)
- For a tabular classifier, verify a labeled prediction through the configured serving protocol. [KServe scikit-learn example](https://kserve.github.io/website/docs/model-serving/predictive-inference/frameworks/sklearn)
- When serving a language model yourself, check the client API against the model and server configuration. [vLLM online serving examples](https://docs.vllm.ai/en/latest/serving/online_serving/)
