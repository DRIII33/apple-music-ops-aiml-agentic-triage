# Dashboard Executive Summary: Music Content Operations AIML Command Center

## Overview
The **Music Content Operations AIML Command Center** (built in Looker Studio atop Google BigQuery dataset `driiiportfolio.apple_music_ops_aiml`) provides Music Content Operations leadership, Data Science, and AI/ML Engineering teams with a unified operational view of agentic automation performance, model calibration, and live Human-in-the-Loop (HITL) queue management.

---

## Page 1: Executive Operating Model & Model Calibration
Designed for **Operations Leadership and Engineering Leads** to monitor throughput, quality guardrails, and ROI leverage:

1. **Executive KPI Scorecards (`vw_executive_kpi_summary`)**
   - **Total Ingested Tracks:** Total unique catalog recordings evaluated by the pipeline.
   - **Touchless Automation Rate (`%`):** Share of records routed to `AUTO_COMMIT` without human intervention.
   - **P1 Editorial Escalations:** High-profile releases routed to the 2-hour human editorial protection queue.
   - **Artist Collision Cases:** Records flagged for multi-MBID artist name ambiguity.
   - **Estimated Reviewer Hours Saved:** Conservative operational capacity reclaimed via touchless triage.

2. **Ingestion Channel vs. Routing Outcome (Stacked Bar Chart)**
   - Breaks down `AUTO_COMMIT`, `HITL_P1_EDITORIAL_QUEUE`, and `HITL_P2_STANDARD_QUEUE` volume across distributor tiers (`Major_Label_DDEX` vs. `Open_Aggregator`), highlighting where upstream metadata hygiene degrades automation rates.

3. **Precision-Coverage Calibration Curve (`threshold_sensitivity`)**
   - Plots confidence thresholds (`0.50` to `0.95`) on the X-axis against **Empirical Golden Set Precision (`%`)** and **Autonomous Coverage (`%`)** on dual Y-axes—visually validating `0.75` as the optimal operating gate.

4. **Root Cause Risk Signal Breakdown (`vw_rca_risk_breakdown`)**
   - Ranks the specific risk triggers (`ARTIST_COLLISION`, `MISSING_OR_INVALID_ISRC`, `AMBIGUOUS_GENRE_MARGIN`, `LOW_MODEL_CONFIDENCE`) driving human review volume to guide engineering backlog prioritization.

---

## Page 2: Human-in-the-Loop (HITL) Reviewer Triage Console Prototype
Designed for **Content Operations Specialists and Vendor QA Leads** to demonstrate the exact UI/data contract (`schemas/hitl_reviewer_queue_contract.json`) required for high-speed, low-bias human adjudication:

1. **Interactive Triage Filters**
   - Filter live queues by `routing_decision` (`HITL_P1` vs. `HITL_P2`), `sla_tier`, `ingestion_channel`, and `risk_signals`.

2. **Prioritized Reviewer Worklist (`vw_hitl_reviewer_queue`)**
   - Ordered by SLA urgency (`P1 Editorial` first) and ascending model confidence so the highest-risk edge cases surface immediately.
   - Surfaces **Track Title**, **Primary Artist**, **Candidate MBID**, **Artist Disambiguation Note**, **ISRC**, **Agent Predicted Genre**, **Model Confidence (`%`)**, **Runner-Up Genre**, and **Explicit Risk Signals** side-by-side—eliminating manual cross-database lookups and reducing reviewer automation bias.
