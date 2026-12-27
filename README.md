<div align="center">

<h1 align="center">Hachem Brahimi</h1>

<p align="center"><strong>AI/ML Engineer · Data Science · MLOps</strong></p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=8B8AFF&center=true&vCenter=true&width=600&height=30&lines=Every+model+vs+a+simple+baseline;Limits+written+down%2C+results+reported+as+they+are" alt="Every model vs a simple baseline. Limits written down, results reported as they are.">

<p align="center"><a href="https://brahimi-hachem.github.io"><img src="https://img.shields.io/badge/Portfolio-brahimi--hachem.github.io-8B8AFF?style=flat&logo=githubpages&logoColor=white" alt="Portfolio"></a><a href="https://www.linkedin.com/in/hachembrahimi/"><img src="https://img.shields.io/badge/LinkedIn-hachembrahimi-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a><a href="mailto:brahimihachem08@gmail.com"><img src="https://img.shields.io/badge/Email-brahimihachem08%40gmail.com-444?style=flat&logo=gmail&logoColor=white" alt="Email"></a><a href="https://brahimi-hachem.github.io/cv.pdf"><img src="https://img.shields.io/badge/CV-PDF-8B8AFF?style=flat&logo=readthedocs&logoColor=white" alt="CV (PDF)"></a></p>

</div>

### Hey, I'm Hachem 👋

I'm a Statistics & Data Science Master's graduate from ENSSEA, Algeria, working at the intersection of Machine Learning, AI Engineering, and MLOps.

I enjoy taking ideas beyond notebooks: building models, designing evaluation pipelines, experimenting with local LLMs, and turning prototypes into systems that can actually be used.

My approach to engineering is simple: measure before claiming, establish a baseline before adding complexity, and be honest about what doesn't work.

**What I build**

| Machine Learning | AI Engineering | MLOps |
|---|---|---|
| Forecasting, statistical modeling, classification, and model evaluation. | Local LLMs, RAG systems, inference APIs, and evaluation frameworks. | Experiment tracking, model versioning, reproducible pipelines, testing, and containerization. |

My academic background includes a Master's thesis on spatiotemporal Transformers for weather forecasting across Algeria.

I'm currently focused on becoming a stronger AI/ML engineer by building practical systems, understanding the infrastructure behind them, and documenting what I learn along the way.

I believe a model should earn its complexity through evidence, not assumptions.

## Projects

Each ML project README covers the problem, data, method, results and limits.

### Computer vision

<table>
<tr>
<td valign="top" width="50%">

**[building-footprints-unseen-cities](https://github.com/Brahimi-Hachem/building-footprints-unseen-cities)**<br>
**Finds buildings in satellite images, then tests the model on a city it never saw.**<br>
F1 0.871 on new streets of Las Vegas, but **0.152** on the Khartoum test zone. A third training city and 100 local tiles bring it to **0.453**, and it still misses 59% of the buildings there.<br>
<sub>PyTorch · U-Net · rasterio · MapLibre</sub>

</td>
<td valign="top" width="50%">

**[drone-traffic-counter](https://github.com/Brahimi-Hachem/drone-traffic-counter)**<br>
**Counts vehicles in drone video and checks the result against a hand count.**<br>
On three one-minute test clips, **2 missed and 1 extra** out of 80 hand-counted vehicles. Pretrained detector, no fine-tuning; a small test on easy daytime video.<br>
<sub>RF-DETR · ByteTrack · OpenCV · pytest</sub>

</td>
</tr>
</table>

### Forecasting & time series

<table>
<tr>
<td valign="top" width="50%">

**[weather-spatiotemporal-forecast](https://github.com/Brahimi-Hachem/weather-spatiotemporal-forecast)**<br>
**Forecasts temperature in Algerian cities the model never saw in training.**<br>
Public rebuild of my thesis at 12 locations. 1-hour MAE **0.502 °C** vs 0.728 °C for persistence. At 24 hours it does not beat persistence, and the README shows it.<br>
<sub>PyTorch · LightGBM · pandas · NASA POWER</sub>

</td>
<td valign="top" width="50%">

**[energy-demand-forecasting](https://github.com/Brahimi-Hachem/energy-demand-forecasting)**<br>
**Day-ahead demand forecast for the Belgian power grid.**<br>
LightGBM MAE **327 MW** vs 388 MW seasonal naive and 500 MW SARIMA, over a 4-fold rolling backtest.<br>
<sub>LightGBM · statsmodels · pandas</sub>

</td>
</tr>
</table>

### ML & statistics

<table>
<tr>
<td valign="top" width="50%">

**[fraud-detection-cost-threshold](https://github.com/Brahimi-Hachem/fraud-detection-cost-threshold)**<br>
**Fraud classifier whose decision threshold is set by what errors cost, not by 0.5.**<br>
Test PR-AUC **0.800** (95% CI 0.690 to 0.868) on 75 frauds.<br>
<sub>LightGBM · scikit-learn · pandas · SHAP</sub>

</td>
<td valign="top" width="50%">

**[ab-test-analysis-r](https://github.com/Brahimi-Hachem/ab-test-analysis-r)**<br>
**An A/B test analysis that checks the experiment before trusting the lift.**<br>
**+0.77 pp** conversion (95% CI +0.60 to +0.94), but the sample-ratio check found a 96/4 split and the planned split is not documented, so the lift needs confirming first.<br>
<sub>R · renv · testthat</sub>

</td>
</tr>
<tr>
<td valign="top" width="50%">

**[ecommerce-sql-analytics-dashboard](https://github.com/Brahimi-Hachem/ecommerce-sql-analytics-dashboard)** · [live dashboard](https://hachem-retail-analytics.streamlit.app)<br>
**Retail transactions modelled in SQL and explored in a seven-page dashboard.**<br>
**22%** of products make 80% of net revenue, from 1.03 million sales lines reconciled to the source file. Practice project on public data.<br>
<sub>SQL · DuckDB · Streamlit · Plotly</sub>

</td>
</tr>
</table>

### NLP, LLM & local AI

<table>
<tr>
<td valign="top" width="50%">

**[arabic-english-text-classification-hf](https://github.com/Brahimi-Hachem/arabic-english-text-classification-hf)**<br>
**Sentiment on Arabic tweets, with errors broken down by dialect marker.**<br>
Fine-tuned XLM-RoBERTa macro-F1 **0.932** vs 0.924 for a TF-IDF baseline.<br>
<sub>PyTorch · Transformers · scikit-learn</sub>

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
qwen3:14b vs gpt-oss:20b: quality a tie at n = 60, speed **91.7 vs 54.6 tokens/s**. Judge agreement kappa 0.71 (CI 0.00 to 1.00) against reference labels, not human labels.<br>
<sub>Python · Ollama · pytest · GitHub Actions</sub>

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

<table>
<tr>
<td valign="top" width="50%">

**[HabitTracker](https://github.com/Brahimi-Hachem/HabitTracker)**<br>
An offline-first habit tracker and planner (installable PWA) with optional Supabase sync.<br>
[Live demo](https://brahimi-hachem.github.io/HabitTracker/)

</td>
<td valign="top" width="50%">

**[notekeeper-api](https://github.com/Brahimi-Hachem/notekeeper-api)**<br>
A notes backend with JWT auth, user-scoped notes and Alembic migrations (FastAPI, PostgreSQL).

</td>
</tr>
</table>

## Stack

<p align="center">
<img src="https://skillicons.dev/icons?i=py,r,sklearn,pytorch,fastapi,docker,githubactions,git&perline=8" alt="Python, R, scikit-learn, PyTorch, FastAPI, Docker, GitHub Actions, Git">
</p>

| Area | Tools |
|---|---|
| Languages & data | Python, R (renv, testthat), SQL, pandas, NumPy, Matplotlib, DuckDB, Plotly, Streamlit |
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
