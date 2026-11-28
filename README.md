# Hawk-Dove Policy Analyzer

**An LLM that reads central bank policy statements, scores how hawkish or dovish they are, and tracks that tone against interest rates and bond yields.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Groq%20%7C%20Gemini-8A2BE2?style=flat)

**Live demo:** _add link_  ·  **Screenshot:** _add to `assets/`_

---

## Problem
Markets move on *how* a central bank says something, not only on what it decides. Phrases like "remain vigilant on inflation" versus "supportive of growth" signal future rate moves. Analysts read these statements by hand. This project automates that reading.

## Approach
1. **Collect:** downloads RBI Monetary Policy Committee statements (and optionally US Fed FOMC statements).
2. **Split:** breaks each statement into paragraphs on inflation, growth, liquidity and guidance.
3. **Score:** an LLM rates each paragraph from **-2 (very dovish)** to **+2 (very hawkish)** and gives a one-line reason, so every score can be explained.
4. **Aggregate:** builds a tone index for each meeting.
5. **Compare:** plots the tone index against the repo rate and 10-year G-sec yields, and checks whether tone *leads* rate changes.

## Key Features
- Hawk-dove score for every meeting, with the sentences that drove it
- Topic breakdown (inflation vs growth vs liquidity tone)
- Timeline chart of tone vs repo rate and bond yields
- "What changed?" view showing the wording shift between two meetings
- Paste any new statement and get an instant score

## Tech Stack
Python · Pandas · Groq / Gemini API · Plotly · Streamlit

## Results
| Metric | Value |
|---|---|
| Statements analyzed | _TBD_ |
| Correlation of tone with next rate change | _TBD_ |
| Agreement with manual labels (sample of 50 paragraphs) | _TBD_ |

## Getting Started
```bash
git clone https://github.com/chhavikainth/hawk-dove-analyzer.git
cd hawk-dove-analyzer
pip install -r requirements.txt
cp .env.example .env        # add your GROQ_API_KEY or GEMINI_API_KEY
streamlit run app.py
```

## Project Structure
```
├── app.py               # Streamlit dashboard
├── src/
│   ├── scraper.py       # downloads policy statements
│   ├── scorer.py        # LLM hawk-dove scoring
│   └── analysis.py      # tone index + correlation with rates
├── data/                # statements + market data
└── requirements.txt
```

## Roadmap
- Add ECB and Bank of England statements
- Fine-tune a small model (FinBERT) on the LLM labels so it runs cheaply

## Data Sources
Reserve Bank of India (rbi.org.in) · US Federal Reserve (federalreserve.gov)

---

**Author:** Chhavi Kainth · [LinkedIn](https://linkedin.com/in/chhavikainth) · [GitHub](https://github.com/chhavikainth)
