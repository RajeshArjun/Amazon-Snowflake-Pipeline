# Amazon Product Analytics in Snowflake

**An end-to-end data pipeline: raw CSV in, business reports, a dashboard and AI-powered search out.**

We built a medallion-architecture (Bronze → Silver → Gold) data platform in Snowflake for 1,465 Amazon India product listings. The pipeline loads new data automatically, keeps every original record for auditing, and serves the results through a Streamlit dashboard, Cortex Search and Cortex Analyst (questions in plain English, answered with SQL).

![Architecture](architecture.png)

---

## Dataset

[Amazon Sales Dataset (Kaggle)](https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset): **1,465 listings · 1,351 unique products · 16 attributes · 211 category paths**. It includes product names, category hierarchies, prices and discounts (INR), ratings, descriptions and customer reviews.

**Business questions:** How is the assortment spread across categories? Do deeper discounts lead to better ratings? Which categories have quality problems?

## Pipeline

| Layer | What it does |
|---|---|
| **Bronze** | `COPY INTO` from an internal stage. All 16 source columns kept as `VARCHAR`, with the source filename, row number and load timestamp added for tracing each record. |
| **Silver** | Snowflake schema: `FACT_LISTING`, `FACT_REVIEW`, `DIM_PRODUCT`, `DIM_CATEGORY`, `DIM_USER`, plus a lossless `SOURCE_RECORD` table that can rebuild Bronze exactly. Cleaned and typed, with primary and foreign keys. |
| **Gold** | Three reporting tables, one per business question. Built from one representative listing per product (no double-counting), and missing ratings are excluded rather than counted as zero. |

**Automated incremental loading:** a new CSV in the stage → **Snowpipe** loads it into Bronze (never loading the same file twice) → a **Stream** picks up only the new rows → a **Task** calls `SP_PROCESS_AMAZON()`, which updates Silver and Gold in a single transaction.

**Data quality:** a view of reconciliation checks (Bronze vs. rebuilt Silver, key integrity, review splits) must show 0 violations before anything moves forward.

## Incremental load test

We added a test file of 5 synthetic products, two of them deliberately rated low. **All 10 tables changed exactly as expected.**

![Incremental results](incremental-results.png)

## Findings

- **Electronics** is the largest and most expensive category: 490 products averaging ₹6,225.
- **Deeper discounts don't earn better ratings.** The 75–100% discount band has the lowest average rating (4.00).
- **Home & Kitchen** has the highest share of products rated under 3.5 stars (4.47%).

![Streamlit dashboard](dashboard.png)

## Snowflake AI features

- **AI functions:** `AI_SUMMARIZE`, `AI_CLASSIFY` and `AI_SENTIMENT` on product descriptions. The summaries and class labels are stored in Bronze (1,470 rows updated).
- **Cortex Search:** search of product descriptions by meaning rather than exact words. **9 of 9** test results were relevant, and the new test products ranked #1.
- **Cortex Analyst:** a semantic view with defined metrics (`product_count`, `avg_price_inr`, `low_rated_pct`) answers plain-English questions. **3 of 3** answers matched our reference SQL queries.

![Cortex Analyst](cortex-analyst.png)

## My role

Two-person project. I co-designed and built the pipeline with my partner, from Bronze ingestion through the Gold reports, automated loading, the AI features and the Streamlit dashboard.

## Files

| File | Description |
|---|---|
| `amazon_snowflake_pipeline.ipynb` | Snowflake notebook: full SQL pipeline, checks and AI features (runs inside Snowflake) |
| `Amazon_Snowflake_Presentation.pdf` | Final presentation |
| `*.png` | Figures used in this README |

**Tools:** Snowflake · SQL · Snowpipe · Streams & Tasks · Stored procedures · Cortex AI (Search, Analyst, AI functions) · Streamlit

## Team

Project for MIS 381N Information Management, MS in Business Analytics, UT Austin (Fall 2026).
Julia Fang · **Arjun Rajesh**

---

**Arjun Rajesh** · [Portfolio](https://rajesharjun.github.io) · [LinkedIn](https://www.linkedin.com/in/arjunrajesh21/)
