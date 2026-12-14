<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D0F14,100:8B8AFF&height=200&section=header&text=Hachem%20Brahimi&fontSize=48&fontColor=EEF0F5&fontAlignY=38&desc=ML%20%2F%20MLOps%20Engineer&descSize=18&descColor=EEF0F5&descAlignY=58" alt="Hachem Brahimi - ML / MLOps Engineer" width="100%">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=8B8AFF&center=true&vCenter=true&width=600&height=30&lines=Every+model+vs+a+simple+baseline;Limits+written+down%2C+results+reported+as+they+are" alt="Every model vs a simple baseline. Limits written down, results reported as they are.">

<a href="https://brahimi-hachem.github.io"><img src="https://img.shields.io/badge/Portfolio-brahimi--hachem.github.io-8B8AFF?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/hachembrahimi/"><img src="https://img.shields.io/badge/LinkedIn-hachembrahimi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:brahimihachem08@gmail.com"><img src="https://img.shields.io/badge/Email-brahimihachem08%40gmail.com-444?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

</div>

### Hey, I'm Hachem 👋

I'm a Statistics & Data Science State Engineer from ENSSEA, Algeria, working at the intersection of Machine Learning, AI Engineering, and MLOps.

I enjoy taking ideas beyond notebooks: building models, designing evaluation pipelines, experimenting with local LLMs, and turning prototypes into systems that can actually be used.

My approach to engineering is simple: measure before claiming, establish a baseline before adding complexity, and be honest about what doesn't work.

What I build:

Machine Learning: Forecasting, statistical modeling, classification, and model evaluation.

AI Engineering: Local LLMs, RAG systems, inference APIs, and evaluation frameworks.

MLOps: Experiment tracking, model versioning, reproducible pipelines, testing, and containerization.

My academic background includes a Master's thesis (17/20) on spatiotemporal Transformers for weather forecasting across Algeria.

I'm currently focused on becoming a stronger AI/ML engineer by building practical systems, understanding the infrastructure behind them, and documenting what I learn along the way.

I believe a model should earn its complexity through evidence, not assumptions.

## Projects

Each ML project README covers the problem, data, method, results and limits.

### Forecasting & time series

<table>
<tr>
<td valign="top" width="50%">

**[weather-spatiotemporal-forecast](https://github.com/Brahimi-Hachem/weather-spatiotemporal-forecast)**<br>
**Forecasts temperature in Algerian cities the model never saw in training.**<br>
Public rebuild of my thesis at 12 locations. 1-hour MAE **0.502 °C** vs 0.728 °C for persistence. At 24 hours it does not beat persistence, and the README shows it.

</td>
<td valign="top" width="50%">

**[energy-demand-forecasting](https://github.com/Brahimi-Hachem/energy-demand-forecasting)**<br>
**Day-ahead demand forecast for the Belgian power grid.**<br>
LightGBM MAE **327 MW** vs 388 MW seasonal naive and 500 MW SARIMA, over a 4-fold rolling backtest.

</td>
</tr>
</table>

### ML & statistics

<table>
<tr>
<td valign="top" width="50%">

**[fraud-detection-cost-threshold](https://github.com/Brahimi-Hachem/fraud-detection-cost-threshold)**<br>
**Fraud classifier whose decision threshold is set by what errors cost, not by 0.5.**<br>
Test PR-AUC **0.800** (95% CI 0.690 to 0.868) on 75 frauds.

</td>
<td valign="top" width="50%">

**[ab-test-analysis-r](https://github.com/Brahimi-Hachem/ab-test-analysis-r)**<br>
**An A/B test analysis that checks the experiment before trusting the lift.**<br>
**+0.77 pp** conversion (95% CI +0.60 to +0.94), but the sample-ratio check found a 96/4 split and the planned split is not documented, so the lift needs confirming first.<br>
<sub>R · renv · testthat</sub>

</td>
</tr>
</table>

### NLP, LLM & local AI

<table>
<tr>
<td valign="top" width="50%">

**[arabic-english-text-classification-hf](https://github.com/Brahimi-Hachem/arabic-english-text-classification-hf)**<br>
**Sentiment on Arabic tweets, with errors broken down by dialect marker.**<br>
Fine-tuned XLM-RoBERTa macro-F1 **0.932** vs 0.924 for a TF-IDF baseline.

</td>
<td valign="top" width="50%">

**[rag-local-docs-ollama](https://github.com/Brahimi-Hachem/rag-local-docs-ollama)**<br>
**Local RAG over Kubernetes docs, built evaluation-first.**<br>
Retrieval hit@5 **0.944** on a 60-question golden set over 34 doc pages.<br>
<sub>Ollama · runs fully offline</sub>

</td>
</tr>
<tr>
<td valign="top" width="50%">

**[llm-eval-harness](https://github.com/Brahimi-Hachem/llm-eval-harness)**<br>
**Compares local LLMs with confidence intervals and fails CI on a regression.**<br>
qwen3:14b vs gpt-oss:20b: quality a tie at n = 60, speed **91.7 vs 54.6 tokens/s**. Judge agreement kappa 0.71 (CI 0.00 to 1.00) against reference labels, not human labels.

</td>
</tr>
</table>

### MLOps & serving

<table>
<tr>
<td valign="top" width="50%">

**[ml-model-serving-mlops](https://github.com/Brahimi-Hachem/ml-model-serving-mlops)**<br>
**A fraud model tracked and registered with MLflow, with a FastAPI app around it.**<br>
PR-AUC **0.512** on a time split. Docker image built in CI; not deployed yet. v1, work in progress.<br>
<sub>MLflow · FastAPI · Docker</sub>

</td>
<td valign="top" width="50%">

**[llm-inference-gateway](https://github.com/Brahimi-Hachem/llm-inference-gateway)**<br>
**Puts a local Ollama server behind a real API: keys, rate limits, streaming.**<br>
SSE streaming and JSON logs, **16 tests**, Docker image built in CI.<br>
<sub>FastAPI · Docker · GitHub Actions</sub>

</td>
</tr>
</table>

### Other

- **[HabitTracker](https://github.com/Brahimi-Hachem/HabitTracker)**: an offline-first habit tracker and planner (installable PWA) with optional Supabase sync. [Live demo](https://brahimi-hachem.github.io/HabitTracker/)
- **[notekeeper-api](https://github.com/Brahimi-Hachem/notekeeper-api)**: a notes backend with JWT auth, user-scoped notes and Alembic migrations (FastAPI, PostgreSQL).

## Stack

<p align="center">
<img src="https://skillicons.dev/icons?i=py,r,sklearn,pytorch,fastapi,docker,githubactions,git&perline=8" alt="Python, R, scikit-learn, PyTorch, FastAPI, Docker, GitHub Actions, Git">
</p>

| Area | Tools |
|---|---|
| Languages & data | Python, R (renv, testthat), pandas, NumPy, Matplotlib |
| ML & statistics | PyTorch, scikit-learn, LightGBM, statsmodels, SHAP |
| NLP & LLM | Hugging Face Transformers, Ollama, RAG, LLM evaluation |
| Serving & MLOps | FastAPI, MLflow, Docker, GitHub Actions, pytest, Git |
| Other projects | TypeScript, Preact, Vite, Dexie, Supabase, Vitest, PostgreSQL |

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Brahimi-Hachem/Brahimi-Hachem/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Brahimi-Hachem/Brahimi-Hachem/output/github-contribution-grid-snake.svg">
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/Brahimi-Hachem/Brahimi-Hachem/output/github-contribution-grid-snake.svg">
</picture>
