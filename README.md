# Hachem Brahimi

I'm a State Engineer in Statistics and Data Science, graduated from ENSSEA (Algeria), with a strong interest in machine learning, AI engineering, and building practical data-driven systems.



My master's thesis, awarded \*\*17/20\*\*, focused on numerical weather forecasting using Continuous Spatiotemporal Transformers, exploring how deep learning can model temperature and precipitation patterns across Algeria.



Beyond academia, I've worked on applied data science projects and continue to build ML and LLM-powered systems, with a particular interest in local AI infrastructure, model deployment, and end-to-end engineering.



I believe in evidence over hype: testing ideas against simple baselines, measuring actual performance, documenting limitations, and reporting results honestly—even when they don't support the original hypothesis.

## Projects

Each repo has a problem statement, data licence, method, results and limits.

* [weather-spatiotemporal-forecast](https://github.com/Brahimi-Hachem/weather-spatiotemporal-forecast): 1-hour temperature forecasts for Algerian cities unseen in training, MAE 0.502 °C against 0.728 for persistence; it does not beat persistence at 24 hours, and the README says so.
* [fraud-detection-cost-threshold](https://github.com/Brahimi-Hachem/fraud-detection-cost-threshold): fraud classifier with a cost-matrix decision threshold, test PR-AUC 0.800 on 75 frauds (95% CI 0.690 to 0.868).
* [energy-demand-forecasting](https://github.com/Brahimi-Hachem/energy-demand-forecasting): day-ahead Belgian grid demand, LightGBM MAE 327 MW vs 388 seasonal naive and 500 SARIMA over a 4-fold rolling backtest.
* [rag-local-docs-ollama](https://github.com/Brahimi-Hachem/rag-local-docs-ollama): local RAG over 34 Kubernetes doc pages with the evaluation built first, retrieval hit@5 0.944 on a 60-question golden set.
* [arabic-english-text-classification-hf](https://github.com/Brahimi-Hachem/arabic-english-text-classification-hf): Arabic tweet sentiment, fine-tuned XLM-RoBERTa macro-F1 0.932 vs 0.924 for a TF-IDF baseline, with error analysis by dialect marker.
* [llm-inference-gateway](https://github.com/Brahimi-Hachem/llm-inference-gateway): FastAPI gateway in front of a local Ollama server with API keys, rate limiting, SSE streaming and JSON logs; 16 tests, Docker image built in CI.
* [ml-model-serving-mlops](https://github.com/Brahimi-Hachem/ml-model-serving-mlops): fraud model tracked in MLflow and served by FastAPI in Docker, PR-AUC 0.512 on a time split; v1, work in progress.

## Stack

Python, pandas, NumPy, scikit-learn, LightGBM, statsmodels, PyTorch, Hugging Face Transformers, FastAPI, MLflow, Docker, GitHub Actions, pytest, Ollama. SQL (SQL Server), Power BI, Excel.

## Contact

* LinkedIn: [hachembrahimi](https://www.linkedin.com/in/hachembrahimi/)
* Email: brahimihachem08@gmail.com

