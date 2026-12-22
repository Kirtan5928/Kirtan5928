# Kirtan J Gowda

Final-year Computer Science (Cyber Security) student at Ramaiah Institute of Technology, Bengaluru. I build machine learning systems for security, and I test them on real data before I trust them. I recently completed a project internship at DRDO's Aeronautical Development Establishment.

[LinkedIn](https://www.linkedin.com/in/kirtan5928) · [Email](mailto:kirtangowda2005@gmail.com)

## Projects

| Project | What it does | Result | Checks |
| --- | --- | --- | --- |
| [SE Shield](https://github.com/Kirtan5928/SE_Shield) | Detects phishing and social engineering messages | 96.9% recall and precision on 10,925 held-out messages (first-stage classifier) | [![tests](https://github.com/Kirtan5928/SE_Shield/actions/workflows/tests.yml/badge.svg)](https://github.com/Kirtan5928/SE_Shield/actions) |
| [ThreatMapper Pro](https://github.com/Kirtan5928/ThreatMapper-Pro) | Maps log lines to MITRE ATT&CK techniques | False alarms cut from 608 to 0 on 2,000 real Hadoop logs, after tuning two rules on them | [![tests](https://github.com/Kirtan5928/ThreatMapper-Pro/actions/workflows/tests.yml/badge.svg)](https://github.com/Kirtan5928/ThreatMapper-Pro/actions) |
| [RAG Compliance Copilot](https://github.com/Kirtan5928/rag-compliance-copilot) | Answers questions on ESG reports and cites the page | Recall@5 up from 78% to 94% with hybrid search, on 18 questions | [![backend](https://github.com/Kirtan5928/rag-compliance-copilot/actions/workflows/backend.yml/badge.svg)](https://github.com/Kirtan5928/rag-compliance-copilot/actions) [![frontend](https://github.com/Kirtan5928/rag-frontend/actions/workflows/frontend.yml/badge.svg)](https://github.com/Kirtan5928/rag-frontend/actions) |
| [Cross-Dataset NIDS](https://github.com/Kirtan5928/NIDS-Cross-Dataset) | Detects network intrusions across two public datasets | 97.3% accuracy on UNSW-NB15, the harder dataset | |

## How I work

**Automated checks:** GitHub Actions runs tests or a build on every push to main in the projects with a badge above.

**Pull requests:** larger changes, such as the SE Shield data leak fix, go through a branch and a pull request.

**Honest evaluation:** each README states what was measured, on which data, and what the numbers do not show.

## Tools

**Languages:** Python, Java, SQL

**Machine learning:** scikit-learn, XGBoost, Hugging Face Transformers, Pandas, NumPy

**LLMs and retrieval:** Qdrant, BM25, Ollama

**Engineering:** FastAPI, React, Git, GitHub Actions, Linux
