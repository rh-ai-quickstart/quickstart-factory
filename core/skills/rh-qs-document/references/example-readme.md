# Worked README example

This example uses the Product Recommender Quickstart at commit `2a2a656`. The screenshot paths below illustrate Markdown syntax. Replace them with real captures. This upstream example has a destructive uninstall. For generated projects, follow the removal guidance in [evidence hunting](evidence-hunting.md). In a generated README, link the project's own diagram and screenshots relative to its root. The template defines the required sections. [Source checkout](https://github.com/rh-ai-quickstart/product-recommender-system/tree/2a2a656f34b7c81ef632f4f6ce1864e21cd113e0) · [README template](template-structure.md)

---

# Improve product discovery for online shoppers

Let shoppers search a catalog, discover personalized suggestions and weigh customer reviews before choosing what to buy.

## Table of contents

- [Detailed description](#detailed-description)
- [Usage](#usage)
- [Requirements](#requirements)
- [Deploy](#deploy)
- [Repository structure](#repository-structure)
- [References](#references)
- [Technical details](#technical-details)
- [Tags](#tags)

## Detailed description

### The challenge

Shoppers may know what they need without knowing a product's name. Once they find a candidate, a star rating alone cannot tell them which complaints might affect their purchase.

### Our solution

Shoppers can search with words or a picture and browse suggestions tailored to their account. From a product page they can request a summary of the strengths and concerns that other customers reported.

### Architecture

![The storefront matches a text or image search against products in its catalog.](https://raw.githubusercontent.com/rh-ai-quickstart/product-recommender-system/2a2a656f34b7c81ef632f4f6ce1864e21cd113e0/docs/images/search_by.drawio.png)

1. The shopper enters a search in the storefront.
2. The search service encodes the query for comparison with catalog items.
3. The backend retrieves items with similar embeddings.
4. The storefront displays the matching products.

## Usage

Open the deployed storefront to try either journey. [Deployment](#deploy)

### Search the catalog

1. Open search, choose **Text**, and enter a description of an item from the catalog. For a picture, choose **Upload** or **URL**.

   `![The search controls with a representative catalog query](docs/images/search-query.png)`

2. Select **Search** and inspect the product cards on the results page.

   `![The returned products with the query visible](docs/images/search-results.png)`

### Weigh a recommended product

1. Sign in with one of the seeded demo accounts, using the credentials in the [demo users file](https://github.com/rh-ai-quickstart/product-recommender-system/blob/2a2a656f34b7c81ef632f4f6ce1864e21cd113e0/backend/src/config/test_users.yaml). Open **Recommended for You**.

   `![The recommendation gallery for this shopper](docs/images/recommendations.png)`

2. Open a product with at least four reviews. Select **AI Summarize** on the product page.

   `![The reviews and summary button before opening the dialog](docs/images/product-reviews.png)`

3. Read the **AI Review Summary** dialog for customer sentiment, strengths, concerns and a recommendation.

   `![The dialog with a generated summary](docs/images/review-summary.png)`

4. Close the dialog and repeat with a product that has one to three reviews. The dialog tells you there are too few reviews to summarize.

   `![The result for the product with too few reviews](docs/images/too-few-reviews.png)`

## Requirements

### Minimum hardware requirements

The application footprint on an existing cluster is as follows.

- CPU — 6–8 cores.
- Memory — 16–20 GiB.
- Storage — 150–200 GiB.
- GPU for the model — the upstream test used one NVIDIA L40S. With an external model endpoint, the storefront has no GPU requirement.

### Minimum software requirements

- Red Hat OpenShift AI 3.4+ with AI Pipelines and the Feast Operator managed. The reference was tested on OpenShift 4.22.6 and OpenShift AI 3.4.4 with Feast 0.62.0.
- A reachable chat-completions endpoint, model name and API key for review summaries. The upstream in-cluster setup uses KServe.
- The installer uses `oc` 4.17.0+ and Helm 3.x. The tested clients were `oc` 4.17.0 and Helm 3.17.2.
- Git, Make and jq — TODO: confirm minimum client versions.

### Required user permissions

Use namespace admin access in a dedicated OpenShift project to manage workloads, persistent volume claims, Feast resources and a pipeline server. The cluster must be able to pull images from Quay and the Red Hat registry.

## Deploy

### Install on OpenShift

1. Sign in and create an unused project for this demo. Cleanup deletes the entire project, and the application seeds accounts with publicly documented demo passwords.

   ```bash
   read -rp 'OpenShift API URL: ' OCP_API
   oc login "$OCP_API"
   read -rp 'New demo project name: ' DEMO_NS
   oc new-project "$DEMO_NS"
   git clone https://github.com/rh-ai-quickstart/product-recommender-system.git
   cd product-recommender-system
   git checkout 2a2a656f34b7c81ef632f4f6ce1864e21cd113e0
   cd helm
   ```

2. Choose how to supply the model. With an external endpoint, obtain its base URL, model identifier and key from its operator. For an in-cluster model, deploy through OpenShift AI first, enable authenticated access and obtain its route and token. Verify the model connection with a sample chat request before installing the storefront. [Upstream model setup](https://github.com/rh-ai-quickstart/product-recommender-system/blob/2a2a656f34b7c81ef632f4f6ce1864e21cd113e0/README.md#rhoai-30-model-deployment-steps)

3. Give the application the endpoint base URL without a trailing slash or `/v1`. The backend appends the chat-completions path. Create the `llama-api` Secret that the backend reads.

   ```bash
   read -rp 'Model base URL: ' MODEL_ENDPOINT
   read -rp 'Model identifier: ' MODEL_NAME
   read -rsp 'Model API key: ' MODEL_KEY
   printf '\n'
   printf '%s' "$MODEL_KEY" | oc -n "$DEMO_NS" create secret generic llama-api \
     --from-file=SUMMARY_LLM_API_KEY=/dev/stdin --from-literal=LLM_API_KEY=''
   unset MODEL_KEY
   ```

4. Choose credentials for this demo's object store and install the releases. The chart setting below selects the existing model Secret.

   ```bash
   read -rp 'New object-store username: ' STORE_USER
   read -rsp 'New object-store password: ' STORE_PASSWORD
   printf '\n'
   make install NAMESPACE="$DEMO_NS" \
     storage.accessKeyId="$STORE_USER" storage.secretAccessKey="$STORE_PASSWORD" \
     MODEL_NAME="$MODEL_NAME" MODEL_ENDPOINT="$MODEL_ENDPOINT" \
     EXTRA_HELM_ARGS='--set llm.secret.create=false'
   unset STORE_PASSWORD
   ```

### Validate the deployment

From the same `helm/` directory, inspect deployment status and print the storefront address.

```bash
make status NAMESPACE="$DEMO_NS"
oc -n "$DEMO_NS" get route product-recommender-system-frontend -o jsonpath='https://{.spec.host}{"\n"}'
```

Open the address and follow [Usage](#usage). Check that search returns product cards and that a product with four reviews or more displays a generated summary.

### Delete

Verify that `DEMO_NS` names the disposable project. Uninstall removes its releases, data and the project itself.

```bash
make uninstall NAMESPACE="$DEMO_NS"
```

## Repository structure

```text
├── frontend/                 Storefront, search and review dialog
├── backend/                  Recommendation and review APIs
├── recommendation-core/      Recommendation models and shared utilities
├── recommendation-training/  Training pipeline
├── helm/                     Installation, status and removal
└── docs/images/              Search, training and inference diagrams
```

## References

- [Deployment and removal guide](https://github.com/rh-ai-quickstart/product-recommender-system/blob/2a2a656f34b7c81ef632f4f6ce1864e21cd113e0/helm/README.md)
- [Shopper accounts and recommendation paths](https://github.com/rh-ai-quickstart/product-recommender-system/blob/2a2a656f34b7c81ef632f4f6ce1864e21cd113e0/backend/README.md)
- [Red Hat OpenShift AI documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed)
- [Red Hat OpenShift Container Platform documentation](https://docs.redhat.com/en/documentation/openshift_container_platform)
- [Feast feature store](https://docs.feast.dev/) · [pgvector similarity search](https://github.com/pgvector/pgvector) · [KServe model serving](https://kserve.github.io/website/)

## Technical details

- **OpenShift AI Pipelines** runs the training and batch scoring workflow.
- **OpenShift AI model serving** can host the review-summary model through KServe. The application also accepts an existing endpoint.
- **Feast** supplies features to the recommendation service. Seeded shoppers can use recommendations computed from prior interactions.
- **PostgreSQL with pgvector** stores vectors for similarity search. The training pipeline writes artifacts to S3-compatible storage.

## Tags

**Title:** Improve product discovery for online shoppers

**Description:** Let shoppers search a catalog, discover personalized suggestions and weigh customer reviews before choosing what to buy.

**Industry:** Retail

**Product:** OpenShift AI

**Use case:** Personalization
