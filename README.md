# Chart-Aware Financial RAG

**Ask questions about annual reports and get answers from the text *and* the charts and tables, using multimodal retrieval with ColPali.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat)

**Live demo:** _add link_  ·  **Screenshot:** _add to `assets/`_

---

## Problem
Most numbers in financial reports live in charts and tables. Standard RAG converts PDFs to text, which mangles tables and loses charts completely. So when you ask "What was the revenue trend over 5 years?", it can't answer.

## Approach
1. **Index pages as images:** every PDF page is turned into an image and embedded with **ColPali**, a vision-language retriever that "sees" the layout, charts and tables.
2. **Retrieve:** your question is matched against the page images, and the top pages are returned.
3. **Answer:** a vision LLM reads the retrieved pages and answers, citing the page number.
4. **Show evidence:** the app displays the page it used, so you can verify the answer.

## Key Features
- Answers questions about bar charts, line charts and tables
- Page citations with a thumbnail of the source page
- Side-by-side comparison with a text-only RAG baseline
- Upload any PDF report

## Tech Stack
Python · ColPali (via `byaldi`) · Qwen2-VL / Gemini Vision · Gradio · Hugging Face Spaces

## Results — ColPali vs text-only RAG
| Question type | Text-only RAG | Chart-Aware RAG |
|---|---|---|
| Text questions | _TBD_ | _TBD_ |
| Table questions | _TBD_ | _TBD_ |
| Chart questions | _TBD_ | _TBD_ |

_Evaluated on a hand-made set of 30 questions from 3 annual reports._

## Getting Started
```bash
git clone https://github.com/chhavikainth/chart-aware-rag.git
cd chart-aware-rag
pip install -r requirements.txt
cp .env.example .env        # add GEMINI_API_KEY (or run Qwen2-VL locally)
python app.py
```
_Indexing works best on a GPU (Google Colab works)._

## Project Structure
```
├── app.py               # Gradio app
├── src/
│   ├── indexer.py       # PDF → page images → ColPali index
│   ├── retriever.py     # page retrieval
│   └── answer.py        # vision LLM answering
├── eval/                # question set + evaluation script
└── requirements.txt
```

## Acknowledgements
ColPali: Faysse et al., 2024 · `byaldi` library by Answer.AI

---

**Author:** Chhavi Kainth · [LinkedIn](https://linkedin.com/in/chhavikainth) · [GitHub](https://github.com/chhavikainth)
