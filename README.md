<h1 align="center">Sanchit Rana</h1>

<p align="center">
  MSc Artificial Intelligence student looking for graduate AI / ML engineer roles.<br>
  University of Bath, dissertation: Distinction (71)
</p>

<p align="center">
  <a href="https://sanchitrana448.github.io">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/sanchit--rana">LinkedIn</a> ·
  <a href="https://github.com/Sanchitrana448?tab=repositories">All repositories</a>
</p>

---

## Looking for

Graduate AI, machine learning and MLOps roles, and remote AI/ML internships in the UK or India.

## Projects

Each project has a live demo, CI that runs the tests on every push, and an evaluation script that rewrites its `RESULTS.md`. The numbers below come from those files.

### 1. ResearchPilot AI: a research assistant that checks its own citations
[Repo](https://github.com/Sanchitrana448/researchpilot-ai) · [Live demo](https://researchpilot-ai-yw7y.onrender.com) · ![tests](https://github.com/Sanchitrana448/researchpilot-ai/actions/workflows/ci.yml/badge.svg)

- **Problem:** many RAG demos cite sources that don't exist or don't support the claim.
- **What I built:** a 7-stage pipeline (planner, retrieval, ranking, contradiction check, synthesis, citation validator, quality control). Retrieval is vector search over bge-small embeddings in Qdrant. Every citation is checked against the evidence that was retrieved, and if there is no evidence it refuses to answer.
- **Result:** on the public BEIR SciFact benchmark (5,183 abstracts, 300 queries), NDCG@10 is 0.706 against 0.652 for BM25 keyword search (+8.2%). 0 invalid citations, and 26 of 26 off-topic questions refused.
- **Limits:** cross-encoder re-ranking gave no gain on SciFact, so it is off. I set the off-topic threshold on a small hand-written set.

### 2. DocMind AI: document extraction that flags what it isn't sure of
[Repo](https://github.com/Sanchitrana448/docmind-ai) · [Live demo](https://docmind-ai-8uct.onrender.com) · ![tests](https://github.com/Sanchitrana448/docmind-ai/actions/workflows/ci.yml/badge.svg)

- **Problem:** OCR can read `$24.50` as `$2450`. That looks like a valid number, so nothing downstream notices.
- **What I built:** OCR, classification and field extraction, with a confidence score for each field, validation rules and a human review step.
- **Result:** across 35 generated documents (including blurred and downscaled scans, and receipts paid in cash), no wrong total or date came back without being sent to review.
- **Limits:** the extractors are rules, so unusual layouts will fail. A layout-aware model is the obvious next step.

### 3. MLForge: a churn pipeline with the steps people tend to skip
[Repo](https://github.com/Sanchitrana448/mlforge) · [Live demo](https://mlforge-o15e.onrender.com) · ![tests](https://github.com/Sanchitrana448/mlforge/actions/workflows/ci.yml/badge.svg)

- **Problem:** the model scored 0.76 ROC-AUC on the test set, but at the default threshold it caught only 30% of churners.
- **What I built:** data validation, a three-way split, a versioned model registry, a FastAPI service, drift detection and a cost-based threshold analysis.
- **Result:** choosing the threshold on validation data raised test recall from 0.30 to 0.90 and cut total cost by 48%, under the cost assumptions stated in the README.
- **Limits:** the data is synthetic, and the cost model assumes every retention offer works.

> The demos run on a free tier, so the first request after a quiet period can take up to a minute.

## Tools

`Python` · `FastAPI` · `Qdrant` · `ONNX Runtime` · `scikit-learn` · `Tesseract OCR` · `Docker` · `GitHub Actions` · `pytest`
