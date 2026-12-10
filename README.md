# Marouane El Hadari

I’m a final-year engineering student in computer science and applied mathematics at Grenoble INP – Ensimag, where I’m also completing a master’s in artificial intelligence. I build AI tutors, evaluate how language models choose tools, and work on the systems that serve them.

I’m looking for a **six-month internship starting in February 2027** in agentic AI, applied AI, ML engineering or MLOps. [Connect on LinkedIn](https://www.linkedin.com/in/marouane-el-hadari-24663730b/)

## Burhan Study

I designed the multimodal tutoring pipeline for a learning platform for Moroccan students. A student can ask for a hint about a photographed exercise, a PDF page or a video excerpt. The tutor uses the approved curriculum and routes complex scientific diagrams to a second model.

Five services run on Google Cloud Run. Cloud Tasks dispatches tutoring jobs, and PostgreSQL stores response events so a student can reconnect halfway through an answer. [Explore Burhan Study](https://burhanstudy.com/)

## Selected engineering work

| Project | What you can inspect |
| --- | --- |
| [Forecast Investigator](https://github.com/marouane5/forecast-investigator) | Replay a local Qwen agent’s tool choices in LangGraph. Twelve scored investigations show the evidence behind each answer, including where the agent missed the question. |
| [MLOps release pipeline](https://github.com/marouane5/forecast-release-pipeline) | Follow a model from MLflow into a running FastAPI service. The recorded release promotes a candidate, rejects a weaker model and rolls back while the API keeps serving. |
| [Prefix caching for LLM inference](https://github.com/marouane5/prompt-cache-lab) | On an RTX 5070 Laptop GPU, reusing a 4,096-token prefix cut median time to first token from 259 to 53 ms. The benchmark also shows why caching was slower at 128 tokens. |

## Research and project milestones

- **November 2026** · Published a simulation of battery dispatch against 8,784 hours of Danish electricity prices. The replay lets you inspect each day’s schedule and compare it with a perfect-price baseline. [Code and replay](https://github.com/marouane5/grid-dispatch-backtest)
- **August 2026** · Co-authored *Learning to Difference* after my internship at Laboratoire d’informatique de Grenoble. I integrated PatchTST and TQNet into the AdaRDiff forecasting pipeline and benchmarked them on NVIDIA H200 GPUs. [Read the preprint](https://arxiv.org/abs/2608.28134)
- **Summer 2025** · Built and deployed a WhatsApp assistant at CEAC that answered technical support questions using OCR and retrieval over internal documentation.
