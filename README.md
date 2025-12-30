# Customer Entity Resolution (CER360) – Academic Project
Customer 360 - Customer Entity Resolution demo for CIS 731 class

This project demonstrates an end-to-end Customer Entity Resolution (CER) workflow,
completed as part of graduate coursework in the Master of Data Analytics program at Kansas State University.

Status: Academic project – no further development planned.

## Execution Environment

These notebooks were developed and executed in Databricks (Spark) and rely on
Databricks runtime features (e.g., Spark session, DBFS, and cluster libraries).

They are shared here for transparency of approach and code structure.
Running end-to-end requires a Databricks workspace (or equivalent Spark environment).

## Problem Framing
Organizations often maintain fragmented customer records across CRM, support,
and marketing systems. This project explores both rule-based and machine learning
approaches to identifying whether two records represent the same real-world entity.

## Project Flow
1. Synthetic data generation across multiple systems
2. Candidate pair generation and blocking
3. Feature engineering for identity resolution
4. Baseline rule-based matching
5. Machine learning model training and evaluation

## Techniques Used
- Synthetic data generation with controlled noise
- Blocking strategies to reduce pair explosion
- String similarity metrics (fuzzy matching)
- Baseline rules vs supervised ML comparison
- Model evaluation using ROC / PR metrics

## Use of Generative AI Tools
Generative AI tools were used during development to assist with
syntax-level coding, troubleshooting, and iteration speed.

All problem framing, workflow design, feature selection, modeling decisions,
and evaluation criteria were defined by the author.

## How to Run (Databricks)

1. Import the notebooks into Databricks (Repos or Workspace import).
2. Attach to a cluster (Databricks Runtime with Spark).
3. Install required Python libraries.
4. Execute notebooks in order:
   01_generate_data → 02_build_pairs → 03_features → 04_baseline_rules → 05_train_eval

## Notes
This repository reflects an academic submission and is intentionally left
as-is to preserve coursework context.

Focus is on problem framing, methodology, and evaluation rather than production hardening.
