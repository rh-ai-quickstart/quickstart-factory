# Worked README example

This example models a new Quickstart based on [Product Recommender](https://github.com/rh-ai-quickstart/product-recommender-system/tree/2a2a656f34b7c81ef632f4f6ce1864e21cd113e0). The clone URL, root Make targets, environment template and screenshot paths illustrate the [README template](template-structure.md). The upstream project has a different installer. Use the actual checkout's commands, configuration and images when writing a README.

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

For the whole storefront with an external model endpoint, plan for the
following estimated capacity on OpenShift.

- CPU — 6–8 cores.
- Memory — 16–20 GiB.
- Storage — 150–200 GiB.
- GPU — none for an external endpoint. One example configuration for a self-hosted model uses one NVIDIA L40S.

### Minimum software requirements

- OpenShift with Red Hat OpenShift AI 3.4+, AI Pipelines and the managed Feast Operator.
- A chat-completions endpoint, model name and API key for review summaries.
- `oc` 4.17.0+, Helm 3.x, Git, Make and jq.

### Required user permissions

Use namespace admin access in a dedicated OpenShift project to manage workloads, persistent volume claims, Feast resources and a pipeline server. The cluster must be able to pull images from Quay and the Red Hat registry.

## Deploy

### 1. Clone the repository

After `oc login`, select a network-restricted project with `oc project my-demo`. Demo accounts use public passwords. Replace `my-demo` and `YOUR-ORG` with your project and organization.

```bash
git clone https://github.com/YOUR-ORG/product-recommender.git
cd product-recommender
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` with your provider’s endpoint, API token and model ID. Keep this file private.

```dotenv
OPENAI_API_ENDPOINT=https://your-llm-host/v1
OPENAI_API_TOKEN=your-api-key
OPENAI_MODEL=your-model-id
```

### 3. Deploy

```bash
make deploy
```

Open the printed URL and [search for a product](#usage). You should see product cards.

### 4. Undeploy

Remove the app and keep its persistent data in the project.

```bash
make undeploy
```

### Other commands

- `make verify` checks the running storefront and its services.
- `make teardown` asks for confirmation before deleting **all Quickstart resources and data** in the project. Delete your local `.env` separately.

## Repository structure

```text
├── Makefile                  Deploy, verify and remove the Quickstart
├── .env.example              Model settings
├── frontend/                 Storefront, search and review dialog
├── backend/                  Recommendation and review APIs
├── recommendation-core/      Recommendation models and shared utilities
├── recommendation-training/  Training pipeline
├── deploy/helm/              OpenShift charts
└── docs/images/              Search, training and inference diagrams
```

## References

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
