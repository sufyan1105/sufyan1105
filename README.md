# Hi, I'm Sufyan Arshad Kadiwala 👋

Master's student in **AI & Robotics** at Hof University of Applied Sciences, Germany, with a Bachelor's in AI & Data Science.
I build data and ML projects end to end: pipelines, models, evaluation, and deployment. I measure every model against a simple baseline and write down where it fails.

**Open to:** Werkstudent · Internship · Data Science / ML / Data Engineering roles in Germany

[Portfolio](https://sufyankadiwala.de) · [LinkedIn](https://www.linkedin.com/in/sufyan-arshad-kadiwala-a35717290/)

---

## Featured projects

### ⚡ [German Power Demand Forecast + AI Analyst](https://github.com/sufyan1105/DE-power-forecast)
Forecasts Germany's hourly electricity demand for the next day, every morning, from Bundesnetzagentur (SMARD) grid data and weather.
**[Live dashboard](https://de-power-forecast.jollysmoke-571ef202.germanywestcentral.azurecontainerapps.io)**

- Daily pipeline on **GitHub Actions** → **Databricks** → **dbt** (13 data tests) → gradient-boosting forecast
- **2.1 % live error** (MAPE) vs. 8.2 % for a last-week baseline; **40 % lower error** in a 12-window backtest
- LLM agent with read-only SQL and forecast tools, also exposed as an **MCP server**; evaluated by hand on 30 questions
- FastAPI + Docker on **Azure Container Apps**

`Python` `SQL` `dbt` `Databricks` `scikit-learn` `FastAPI` `Docker` `Azure` `LLM agents` `MCP`

### 🎓 [RAG-based AI Teaching Assistant](https://github.com/sufyan1105/RAG-based-AI-Teaching-Assistant)
Ask a question about a video course and get the exact video and timestamp that answers it. Runs fully locally.

- Whisper transcription → bge-m3 embeddings → cosine retrieval → Llama 3.2 answers, served by Ollama
- One command to run: `docker compose run --rm app`

`RAG` `Whisper` `Ollama` `Embeddings` `Docker`

### 💊 [Pharma Sales Forecasting](https://github.com/sufyan1105/Pharma-Sales-Prediction)
Does Prophet beat simple, explainable models on weekly pharmacy sales? Mostly not: a linear model with month features won on the noisy category.

- Time-based split, seasonal-naive baseline, and an honest "where it fails" analysis

`Time series` `Prophet` `scikit-learn`

### 🚲 [Bike Sharing Demand Prediction](https://github.com/sufyan1105/Bike-sharing-demand-prediction)
Hourly rental demand with leakage-free features, cyclical encoding and a chronological test set. Random Forest reaches **R² = 0.893**.

`Regression` `Feature engineering` `scikit-learn`

<details>
<summary>More ML projects</summary>

- [Medical Insurance Cost Prediction](https://github.com/sufyan1105/Medical-Insurance-Cost-Prediction)
- [Used Car Price Prediction](https://github.com/sufyan1105/Used-Car-Price-Prediction)
- [House Price Prediction](https://github.com/sufyan1105/House-Price-Prediction)
- [Neural Network on MNIST](https://github.com/sufyan1105/Training-Neural-Network-on-MNIST-)
- [Mileage Prediction](https://github.com/sufyan1105/Mileage-prediction)
- [Wine Quality Prediction](https://github.com/sufyan1105/Wine-quality-prediction)

</details>

---

## Tech stack

| Area | Tools |
|---|---|
| Languages | Python, SQL |
| ML & forecasting | scikit-learn, gradient boosting, Prophet, Pandas, NumPy |
| LLMs | RAG, tool-calling agents, MCP, Ollama, Whisper, embeddings |
| Data engineering | dbt, Databricks, DuckDB, GitHub Actions |
| Deployment | Docker, FastAPI, Azure Container Apps |
| Visualisation | Matplotlib, Seaborn, Chart.js, Tableau |
