# Executive Summary: Scaling Music Content Operations via Agentic AI & HITL Governance

## 1. Business Scenario
Global digital music streaming services ingest tens of thousands of new tracks daily across major record labels, independent distributors, and open aggregators. While human editorial curation establishes cultural authority and brand differentiation, relying exclusively on manual review for routine metadata normalization, artist disambiguation, and genre tagging causes operational costs and turnaround times to scale linearly with catalog volume.

To scale content operations without degrading catalog quality or artist trust, operations leadership must transition from a manual-first workflow to a **hybrid agentic operating model**—where autonomous AI agents resolve high-confidence, routine ingestion tasks end-to-end, and human specialists focus on high-priority, high-risk, and ambiguous edge cases.

---

## 2. Business Problems, Challenges & Operational Bottlenecks
1. **Artist-Entity Collisions:** Common artist names (e.g., *Nova*, *Aurora*, *Phoenix*, *Genesis*, *Ghost*) map to multiple distinct artist entities in global catalogs. Unchecked automated ingestion merges tracks onto the wrong artist profile, triggering high-severity artist escalations and royalty attribution disputes.
2. **Upstream Metadata & ISRC Hygiene Gaps:** Open digital aggregators frequently submit missing or malformed ISO-3901 International Standard Recording Codes (ISRCs) and sparse genre tags, consuming specialist hours on repetitive data cleanup.
3. **Uncalibrated Automation Risk:** Deploying LLM or transformer classifiers without formal confidence gates and deterministic guardrails creates a binary failure mode: either **under-automation** (routing everything to human queues and gaining zero operational leverage) or **over-automation** (auto-publishing misclassified tracks on marquee artist releases).
4. **Reviewer Automation Bias:** Legacy review tools that display only a single predicted label without confidence margins, candidate matches, or explicit risk flags encourage reviewers to rubber-stamp incorrect AI outputs.

---

## 3. Methodology
To model a production-grade solution using real-world public catalog records, this project executes a five-stage pipeline:

1. **Real-World Catalog Ingestion:** Extracted 2,500 live recording records from the open **MusicBrainz Web Service API**, intentionally sampling high-collision artist names alongside classical and contemporary commercial releases (`data/raw/musicbrainz_real_catalog_raw.csv`).
2. **Deterministic Pre-Checks & Agentic Enrichment:**
   - Applied deterministic ISO-3901 ISRC regex validation (`^[A-Z]{2}[A-Z0-9]{3}\d{7}$`), cross-catalog artist-name collision detection, and priority editorial protection flags.
   - Applied a Zero-Shot Transformer classifier (`MoritzLaurer/DeBERTa-v3-base-mnli-fever-anli`) to generate primary genre predictions, confidence scores, runner-up labels, and top-1/top-2 confidence margins.
3. **Three-Tier Routing Gate (`AUTO_COMMIT` vs. `HITL`):**
   - **`AUTO_COMMIT` (Instant Publish):** Zero critical risk flags AND model confidence $\ge 0.75$.
   - **`HITL_P1_EDITORIAL_QUEUE` (2-Hour SLA):** Priority/high-profile releases requiring human editorial protection regardless of model confidence.
   - **`HITL_P2_STANDARD_QUEUE` (24-Hour SLA):** Records flagged for artist collisions, malformed ISRCs, anomalous track durations, or low model confidence ($< 0.75$).
4. **Golden Set Evaluation & Hypothesis Testing:** Benchmarked model predictions against a stratified 250-record ground-truth Golden Set (`data/evaluation/golden_eval_set_250.csv`), performed a confidence threshold sweep (`0.50`–`0.95`), and executed a two-proportion Z-test comparing `AUTO_COMMIT` precision against escalated `HITL` slice precision.
5. **Cloud Warehouse & HITL Console Specification:** Modeled operational RCA views in Google BigQuery (`driiiportfolio.apple_music_ops_aiml`) and specified a structured JSON reviewer contract (`schemas/hitl_reviewer_queue_contract.json`) visualized in Looker Studio.

---

## 4. Key Analytical & Operational Insights
- **Confidence Calibration Isolates Error Risk:** Sweeping confidence thresholds across `0.50–0.95` demonstrates that pairing a `0.75` confidence floor with deterministic collision and ISRC gates separates clean, high-precision records (`AUTO_COMMIT`) from ambiguous edge cases (`HITL`), protecting catalog accuracy while automating routine throughput.
- **Defect Concentration Enables Upstream Leverage:** BigQuery Root Cause Analysis (`sql/02_rca_gap_and_anomaly_detection.sql`) isolates malformed ISRCs and artist collisions by ingestion channel, proving that targeted distributor onboarding rules can eliminate recurring defects before they reach human queues.
- **Structured Signal Surfacing Accelerates HITL Adjudication:** Exposing candidate artist MBIDs, disambiguation strings, runner-up genre candidates, and explicit risk tags inside `vw_hitl_reviewer_queue` eliminates manual cross-system lookups and mitigates reviewer automation bias.

---

## 5. Next Steps & Strategic Recommendations
1. **Deploy a 30-Day Shadow-Mode Pilot:** Run the agentic triage pipeline in parallel with existing manual queues on live distributor feeds to measure real-world precision, latency, and drift against the Golden Set before activating `AUTO_COMMIT`.
2. **Establish a Closed-Loop RLHF / Retraining Pipeline:** Log every human reviewer override in the HITL workstation back into BigQuery to build quarterly fine-tuning datasets for domain-specific music taxonomy models.
3. **Enforce Automated Ingestion Gateways for Repeat Defect Channels:** Use channel-level RCA metrics to institute automated pre-ingestion warnings or rejection thresholds for aggregators exceeding malformed ISRC or missing-metadata limits.
4. **Expand Agentic Coverage to Adjacent Operations:** Replicate the Golden Set + Confidence Gate blueprint across Shazam audio-match disambiguation, lyrics alignment QA, and classical work/movement hierarchy normalization.
