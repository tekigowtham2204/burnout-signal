<div align="center">

# 🔥 Burnout Signal

### Passive Burnout Detection for Junior Physicians

**Scores clinical texts over time for cognitive load markers — no manual journaling required.**

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![NLP](https://img.shields.io/badge/NLP-Analysis-teal.svg)](#)
[![Sentiment](https://img.shields.io/badge/Sentiment-Analysis-pink.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 🧠 Why I Built This

> **Scores clinical texts over time for cognitive load markers — no manual journaling required.**

Doctors write every day — notes, handoffs, discharge summaries. But nobody reads those texts for what they reveal about the writer.

Burnout Signal passively scores clinical texts over time for cognitive load markers:
- **Hedging language** — "possibly", "might consider", "not entirely sure"
- **Reduced specificity** — Vague descriptions replacing precise clinical language
- **Emotional depletion signals** — Flat affect in documentation, shorter sentences

Weekly trend graph, no manual journaling required. The writer doesn't need to know they're being assessed — the text tells the story.

Extension of the HITL pattern from CareNote AI, applied to physician wellness instead of patient care.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📊 **Cognitive Load Scoring** | NLP-based analysis of hedging, specificity, and emotional markers |
| 📈 **Weekly Trend Graphs** | Track burnout indicators over time without manual input |
| 🔍 **Marker Detection** | Identifies specific linguistic patterns associated with cognitive overload |
| 📝 **Passive Analysis** | Works on existing clinical documentation — no extra effort required |
| 🎮 **Demo Mode** | Works without API keys — uses sample clinical texts |
| 🔌 **Multi-LLM Backend** | OpenAI, Gemini, Ollama support |

---

## 🚀 Quick Start

```bash
git clone https://github.com/tekigowtham2204/burnout-signal.git
cd burnout-signal
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

---

## 🎮 How It Works

1. **Input clinical texts (notes, handoffs, summaries) over time**
2. **NLP engine scores each text for cognitive load markers**
3. **Hedging language, reduced specificity, and emotional signals are tracked**
4. **View weekly trend graphs showing burnout trajectory**
5. **Get alerts when markers exceed configurable thresholds**

---

## 📁 Project Structure

```
burnout-signal/
├── app.py                          # Streamlit entry point with trend dashboard
├── src/
│   ├── core/
│   │   ├── signal_detector.py     # NLP-based cognitive load marker detection
│   │   └── trend_tracker.py       # Time-series tracking and alert thresholds
│   └── llm/
│       └── base.py                 # LLM abstraction layer
├── requirements.txt
├── .env.example
├── .gitignore
└── LICENSE
```

---

## 🛠️ Stack

NLP · Sentiment Analysis · Prompt Engineering · Python

---

## 👤 Author

**Gowtham Bhaskar Teki**
- GitHub: [@tekigowtham2204](https://github.com/tekigowtham2204)
- LinkedIn: [gowthambhaskar](https://linkedin.com/in/gowthambhaskar)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
