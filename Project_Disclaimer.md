# Project Disclaimer & Data Governance Statement

## 1. Independent Portfolio Purpose
This repository is an independent technical portfolio project created by **Daniel Rodriguez III** to demonstrate enterprise AI/ML program management, music catalog operations architecture, statistical evaluation frameworks, and Human-in-the-Loop (HITL) workflow design. This work is **not** affiliated with, sponsored by, endorsed by, or representative of proprietary internal tools, models, or confidential operations of **Apple Inc.** or **Google LLC**.

## 2. Data Provenance & Zero-Confabulation Policy
- **Primary Catalog Source:** All track titles, artist names, MusicBrainz Identifiers (MBIDs), release titles, durations, and community genre tags analyzed in this project are retrieved directly from the public, open-license **MusicBrainz Web Service API** (`https://musicbrainz.org/ws/2/`).
- **Operational Telemetry Framing:** Ingestion channel labels (`Major_Label_DDEX`, `Merlin_Indie_Feed`, `Open_Aggregator_A/B`), SLA tiers (`Instant_Catalog_Publish`, `2_Hour_SLA`, `24_Hour_SLA`), and per-track reviewer time-savings estimates (`2.5 minutes/track`) are explicitly labeled operational heuristics modeled to demonstrate enterprise triage governance and ROI sensitivity analysis. No confidential label contracts, proprietary streaming counts, or private user records were accessed or simulated.

## 3. Reproducibility & Open-Source Tooling
All code in `colab_notebooks/` and `sql/` is deterministic (seeded via `random.seed(42)`) and built exclusively on open-source Python libraries (`transformers`, `torch`, `scikit-learn`, `statsmodels`, `pandas`) and cloud free-tier environments (Google Colab, Google BigQuery Sandbox `driiiportfolio`, and Looker Studio).
