<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D0F14,100:8B8AFF&height=200&section=header&text=Hachem%20Brahimi&fontSize=48&fontColor=EEF0F5&fontAlignY=38&desc=Data%20Scientist%20%C2%B7%20Data%20Analyst%20%C2%B7%20ML%20Engineer&descSize=18&descColor=EEF0F5&descAlignY=58" alt="Hachem Brahimi - Data Scientist, Data Analyst, ML Engineer" width="100%">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=8B8AFF&center=true&vCenter=true&width=600&height=30&lines=Forecasting+%C2%B7+ML+pipelines+%C2%B7+local+LLM+tools;Every+result+vs+a+baseline;Limits+documented%2C+results+reported+as+they+are" alt="Forecasting, ML pipelines, local LLM tools. Every result vs a baseline.">

<a href="https://brahimi-hachem.github.io"><img src="https://img.shields.io/badge/Portfolio-brahimi--hachem.github.io-8B8AFF?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/hachembrahimi/"><img src="https://img.shields.io/badge/LinkedIn-hachembrahimi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:brahimihachem08@gmail.com"><img src="https://img.shields.io/badge/Email-brahimihachem08%40gmail.com-444?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

</div>

I am a state engineer in statistics and data science, graduated from ENSSEA (Algeria). I am interested in machine learning, applied AI and data-driven tools.



My master's thesis (mark **17/20**) is a spatiotemporal Transformer that forecasts temperature and rain at 48 locations across Algeria.



Outside my studies, I build ML and LLM projects locally. My focus is local AI tools, model serving and end-to-end pipelines.



I test each idea against a simple baseline, measure the result, write down the limits, and report the result even when it does not support my hypothesis.

## Projects

Most project READMEs cover the problem, data, method, results and limits.

<table>
<tr>
<td valign="top" width="50%">

**[weather-spatiotemporal-forecast](https://github.com/Brahimi-Hachem/weather-spatiotemporal-forecast)**<br>1-hour temperature forecasts for Algerian cities unseen in training, MAE 0.502 °C against 0.728 for persistence; it does not beat persistence at 24 hours, and the README says so.

</td>
<td valign="top" width="50%">

**[energy-demand-forecasting](https://github.com/Brahimi-Hachem/energy-demand-forecasting)**<br>day-ahead Belgian grid demand, LightGBM MAE 327 MW vs 388 seasonal naive and 500 SARIMA over a 4-fold rolling backtest.

</td>
</tr>
<tr>
<td valign="top" width="50%">

**[fraud-detection-cost-threshold](https://github.com/Brahimi-Hachem/fraud-detection-cost-threshold)**<br>fraud classifier with a cost-matrix decision threshold, test PR-AUC 0.800 on 75 frauds (95% CI 0.690 to 0.868).

</td>
<td valign="top" width="50%">

**[ab-test-analysis-r](https://github.com/Brahimi-Hachem/ab-test-analysis-r)**<br>A/B test in R (renv, testthat): +0.77 pp conversion lift (95% CI +0.60 to +0.94). The sample-ratio check found a 96.0% / 4.0% split instead of the 50/50 the test assumed. The planned split is not documented, so the result needs confirming first.

</td>
</tr>
<tr>
<td valign="top" width="50%">

**[arabic-english-text-classification-hf](https://github.com/Brahimi-Hachem/arabic-english-text-classification-hf)**<br>Arabic tweet sentiment, fine-tuned XLM-RoBERTa macro-F1 0.932 vs 0.924 for a TF-IDF baseline, with error analysis by dialect marker.

</td>
<td valign="top" width="50%">

**[rag-local-docs-ollama](https://github.com/Brahimi-Hachem/rag-local-docs-ollama)**<br>local RAG over 34 Kubernetes doc pages with the evaluation built first, retrieval hit@5 0.944 on a 60-question golden set.

</td>
</tr>
<tr>
<td valign="top" width="50%">

**[llm-eval-harness](https://github.com/Brahimi-Hachem/llm-eval-harness)**<br>eval harness for local LLMs with bootstrap CIs and a CI regression gate; qwen3:14b vs gpt-oss:20b, quality a tie at n = 60, speed 91.7 vs 54.6 tokens/s; judge checked against reference labels by Claude, not human labels (kappa 0.71, CI 0.00 to 1.00).

</td>
<td valign="top" width="50%">

**[llm-inference-gateway](https://github.com/Brahimi-Hachem/llm-inference-gateway)**<br>FastAPI gateway in front of a local Ollama server with API keys, rate limiting, SSE streaming and JSON logs; 16 tests, Docker image built in CI.

</td>
</tr>
<tr>
<td valign="top" width="50%">

**[ml-model-serving-mlops](https://github.com/Brahimi-Hachem/ml-model-serving-mlops)**<br>fraud model tracked in MLflow and served by FastAPI in Docker, PR-AUC 0.512 on a time split; v1, work in progress.

</td>
<td valign="top" width="50%">

**[notekeeper-api](https://github.com/Brahimi-Hachem/notekeeper-api)**<br>FastAPI backend for user registration, JWT authentication and user-scoped notes, with PostgreSQL, Alembic and pytest.

</td>
</tr>
<tr>
<td valign="top" width="50%">

**[notekeeper-ui](https://github.com/Brahimi-Hachem/notekeeper-ui)**<br>Streamlit frontend for the NoteKeeper API, with a Dockerfile for deployment.

</td>
<td valign="top" width="50%">

**[tasker](https://github.com/Brahimi-Hachem/tasker)**<br>Command-line task tracker in Python with JSON storage, pyproject.toml packaging and tests.

</td>
</tr>
<tr>
<td valign="top" width="50%">

**[mini-postgreSQL](https://github.com/Brahimi-Hachem/mini-postgreSQL)**<br>PostgreSQL e-commerce schema (customers, products, orders, order items) with joins, aggregations and indexes.

</td>
<td valign="top" width="50%">



</td>
</tr>
</table>

## Stack

<p align="center">
<img src="https://skillicons.dev/icons?i=py,r,sklearn,pytorch,fastapi,docker,githubactions,git&perline=8" alt="Python, pandas, NumPy, scikit-learn, PyTorch, FastAPI, Docker, GitHub Actions, Git">
</p>

Python, R, pandas, NumPy, scikit-learn, LightGBM, statsmodels, PyTorch, Hugging Face Transformers, FastAPI, MLflow, Docker, GitHub Actions, Git, pytest, Ollama, Matplotlib, Flask, n8n, TensorFlow/Keras, XGBoost, Plotly, Seaborn, SQL (SQL Server), Power BI, Excel, Computer vision.

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Brahimi-Hachem/Brahimi-Hachem/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Brahimi-Hachem/Brahimi-Hachem/output/github-contribution-grid-snake.svg">
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/Brahimi-Hachem/Brahimi-Hachem/output/github-contribution-grid-snake.svg">
</picture>
