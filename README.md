# Twitter Sentiment Analysis Dashboard

An end-to-end sentiment analysis pipeline that scores 219K+ tweets using VADER, stores results in PostgreSQL, and visualizes findings in an interactive Power BI dashboard — including a comparison against original tweet labels.

## 📌 Overview

This project analyzes public sentiment on Twitter by:
1. Scoring tweet sentiment using **VADER** (Valence Aware Dictionary and sEntiment Reasoner)
2. Storing structured results in **PostgreSQL**
3. Building an interactive **Power BI** dashboard to explore sentiment distribution and model accuracy

## 🛠️ Tech Stack

- **Python** — data processing, VADER sentiment scoring
- **PostgreSQL** (pgAdmin) — structured data storage
- **Power BI** — dashboard and visualization
- **Libraries:** pandas, vaderSentiment, psycopg2

## 🔄 Pipeline

```
Raw Tweet Data (CSV/Kaggle)
        ↓
Python — VADER Sentiment Scoring
        ↓
PostgreSQL — Structured Storage
        ↓
Power BI — Dashboard & Analysis
```

## 📊 Dashboard Features

- **KPI Cards** — Total Tweets, Positive/Negative/Neutral counts
- **Stacked Bar Chart** — VADER sentiment vs. original labels
- **Treemap** — tweet distribution by label
- **Donut Chart** — overall sentiment share
- **Trend Line** — tweet count by label
- **Match % Measure** — DAX-based accuracy calculation comparing VADER predictions to original labels

## 🔍 Key Insight

VADER performs strongly on tweets labeled **positive** and **neutral**, but shows reduced accuracy on tweets labeled **negative** — largely due to **sarcasm and negation**, a well-documented limitation of lexicon-based sentiment models. This gap is clearly visible in the stacked bar chart and confusion matrix built into the dashboard.

## 🧹 Data Cleaning Notes

During processing, a small number of rows (6 out of 219K+) contained malformed data — tweet text had leaked into the label column, likely due to unescaped commas/newlines in the source CSV. These rows were identified via a mismatch check and excluded from final analysis.

## 📁 Repository Structure

```
├── data/                  # Raw and processed datasets
├── scripts/
│   ├── vader_scoring.py   # Sentiment scoring script
│   └── push_to_postgres.py # Loads scored data into PostgreSQL
├── dashboard/
│   └── sentiment_dashboard.pbix
└── README.md
```

## 🚀 How to Run

1. Clone the repo
2. Install dependencies: `pip install pandas vaderSentiment psycopg2 python-dotenv`
3. Run `vader_scoring.py` to score raw tweets
4. Run `push_to_postgres.py` to load results into PostgreSQL
5. Open `sentiment_dashboard.pbix` in Power BI and connect to your database

## 📈 Results

- **219,306** tweets analyzed
- **56K** positive · **108K** negative · **55K** neutral (VADER-scored)
- Match % measure compares VADER output against original human-annotated labels

## 🔗 Links

- **Portfolio:** [priiyanka21.github.io](https://priiyanka21.github.io)
- **GitHub:** [@Priiyanka21](https://github.com/Priiyanka21)

---

*Part of an ongoing data analytics portfolio focused on building recruiter-ready, end-to-end projects.*
