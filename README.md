### Hi, I'm Nada 👋

I'm a data engineer in İstanbul. I design data models and pipelines that keep history correct: slowly changing dimensions, incremental loads, backfills, and the tests that prove they work. I'm also doing an MSc in Data Science at Sabancı University (multilingual NLP) and building LLM agents that run on local hardware.

**At work** (Buluttan, weather intelligence and renewable-energy forecasting) I designed the plant metadata layer: one versioned (SCD Type 2) source of truth for 630+ wind, solar and hybrid units that 15+ pipelines read from. I also rebuilt our energy-market ingestion end to end on Google Cloud (BigQuery, Cloud Storage).

### Featured projects

**[stripe-scd-pipeline](https://github.com/neda-ibr/stripe-scd-pipeline)** · Python, dbt, DuckDB<br>
Stripe billing data to a star schema with four SCD Type 2 dimensions built from Stripe's event log. Each version is dated by when the change happened in Stripe, so late, duplicate and out-of-order events land in the right place. CI proves an incremental load gives the same tables as a full rebuild (116 dbt tests, 55 Python tests).

**[notebook-ta-agent](https://github.com/neda-ibr/notebook-ta-agent)** · Python, local LLMs (vLLM, MLX)<br>
A teaching-assistant agent that grades Jupyter notebooks against a rubric, one criterion at a time, with an open-weights model, so no student work leaves the machine. Comes with a mock assignment to try it on and 105 automated tests.

**[Personal Bureaucracy Agent](https://github.com/Polixide/Personal_Bureaucracy_Agent)** · LangGraph, RAG · team project<br>
An agent that helps international students through Turkish residence-permit and ID-card procedures. I built the first version of its memory and designed the evaluation (retrieval benchmark, live scenarios, speed).

**[discipline-demon](https://github.com/neda-ibr/discipline-demon)** · Swift<br>
A Mac planner: inbox, routines, read-only Google calendars, and email-my-day. Your data stays on your Mac.

### Tools I use

- **Data:** Python, SQL, BigQuery, dbt, DuckDB, Cloud Storage, Bruin, pandas, PyArrow, Grafana
- **ML and LLMs:** PyTorch, Hugging Face Transformers, vLLM, MLX, LangGraph, RAG
- **Engineering:** Git, GitHub Actions, pytest, Docker

### Elsewhere

[LinkedIn](https://linkedin.com/in/nada-i-362601251/)
