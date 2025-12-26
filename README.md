# Google Play Store Review Trend Analysis (Agentic AI)

## Problem Statement
Product teams need a reliable way to track **issues, feature requests, and feedback trends** from app-store reviews that arrive **daily and unstructured**.

This project implements an **Agentic AI pipeline** that ingests Google Play Store reviews and produces a **30-day rolling trend analysis** of key topics, strictly following the Pulsegen assignment requirements.

---

## Solution Overview
The system is designed as a **multi-agent pipeline**, where each agent has a single, well-defined responsibility.

Daily Reviews
↓
Ingestion Agent
↓
Topic Extraction Agent
↓
Deduplication & Normalization Agent
↓
Trend Aggregation Agent
↓
T-30 → T Trend Report

yaml
Copy code

---

## Agent Responsibilities

### 1. Review Ingestion Agent
- Fetches Google Play Store reviews
- Treats reviews as **daily batches**
- Handles API backfill limitations gracefully  
**Output:** `data/raw_reviews/YYYY-MM-DD.csv`

---

### 2. Topic Extraction Agent
- Extracts **issues, requests, and feedback**
- Designed for **high recall**
- Uses deterministic fallback logic to ensure uninterrupted execution  
**Output:** `data/processed/extracted_topics.csv`

---

### 3. Topic Deduplication & Normalization Agent
- Uses **sentence embeddings** (`all-MiniLM-L6-v2`)
- Applies **cosine similarity** to merge semantically equivalent topics
- Prevents topic explosion and ensures clean trends  

Example:
"delivery guy was rude"
"delivery partner behaved badly"
→ Delivery partner rude

yaml
Copy code

**Output:** `data/processed/normalized_topics.csv`

---

### 4. Trend Aggregation Agent
- Computes rolling **T-30 → T** window
- Rows → Topics  
- Columns → Dates  
- Values → Topic frequency per day  
- Missing dates filled with `0`

**Final Output:** `output/trend_report.csv`

---

## Date Logic
- **T** = latest available review date
- **Window** = T-30 to T
- Continuous calendar dates ensured
- Zero-filled gaps maintain temporal consistency

This exactly matches the assignment specification.

---

## Project Structure
Google-Play-Store-reviews/
├── agents/
├── data/
│ ├── raw_reviews/
│ └── processed/
├── output/
│ └── trend_report.csv
├── main.py
├── requirements.txt
└── README.md

yaml
Copy code

---

## How to Run
```bash
pip install -r requirements.txt
python main.py
Open:

bash
Copy code
output/trend_report.csv
Assumptions & Limitations
Google Play Store does not guarantee full historical backfill

Daily batch ingestion simulates real-world streaming constraints

LLM usage is optional; deterministic fallback ensures reproducibility

Assignment Compliance
Agentic AI approach ✔

No LDA / TopicBERT ✔

Semantic topic deduplication ✔

Correct trend output format ✔

Daily batch processing ✔
