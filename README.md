<img width="1600" height="960" alt="market_feature_importance_gold" src="https://github.com/user-attachments/assets/78b2997c-65a7-4c9b-a1fe-3052cf3cfa49" />
# AurumLLM-QuantEngine
AurumLLM-QuantEngine is an end-to-end Python, SQL, and ML asset forecasting system tracking bullion values. It features a relational SQLite database for market trend analysis, addresses ensemble model extrapolation breakdowns using Ridge Regression ($0.9982\ R^2$), and embeds a Gen AI agent for automated strategic advisory commentary.
AurumLLM-QuantEngine/
An end-to-end Python, SQL, and ML asset forecasting system for tracking and predicting bullion (gold) values. The project combines a relational SQLite database for market trend analysis, a feature-engineered forecasting pipeline, and an embedded Gen AI agent that turns model output into automated strategic advisory commentary.

Market feature importance
Highlights
Relational data layer: SQLite schema and analytical SQL queries for market trend analysis
Feature engineering: dedicated module that builds model-ready market features
Robust forecasting: ensemble models broke down when extrapolating, so the final model uses Ridge Regression, reaching R² = 0.9982
Gen AI advisory agent: produces automated strategic commentary from forecasts and market signals
Diagnostics included: forecast-vs-actual plots, residual/error analysis, and feature importance
The Problem

Gold prices trend strongly over time. Tree-based ensemble models cannot predict beyond the range of values they saw in training, so they flatten out when the price moves into new territory. This project addresses that failure by switching to a regularised linear model (Ridge Regression) that extrapolates with the trend, and then layers a Gen AI agent on top so the numbers come with readable, decision-oriented commentary.

Results
Metric	Value
Final model	Ridge Regression
R²	0.9982

Actual vs. forecasted gold price (Ridge)

Actual vs forecasted - Ridge

Actual vs. forecasted gold price (initial model)

Actual vs forecasted

Error and residual analysis

Residual analysis

AurumLLM-QuantEngine/
├── database.sql                          # SQLite schema / table creation
├── queries.sql                           # Analytical SQL queries for market trends
├── feature_engineering.py                # Feature construction for the model
├── train.py                              # Model training and evaluation
├── pipeline.py                           # End-to-end pipeline orchestration
├── gen_ai_agent.py                       # Gen AI agent for advisory commentary
├── requirements.txt                      # Python dependencies
├── actual_vs_forecasted_gold.png         # Forecast vs actual plot
├── actual_vs_forecasted_gold_ridge.png   # Ridge forecast vs actual plot
├── error_residual_analysis_gold.png      # Residual diagnostics
├── market_feature_importance_gold.png    # Feature importance chart
├── LICENSE
└── README.md

Tech Stack
Language: Python, SQL
Database: SQLite
ML: scikit-learn (Ridge Regression), Pandas, NumPy
Gen AI: LLM-powered advisory agent
Visualisation: Matplotlib
Getting Started
1. Clone the repository
bash
git clone https://github.com/Amisha111/AurumLLM-QuantEngine.git
cd AurumLLM-QuantEngine
2. Install dependencies
bash
pip install -r requirements.txt
3. Configure the Gen AI agent

If the agent uses an API-based LLM, set your key as an environment variable before running:

bash
export API_KEY="your_api_key_here"
4. Run the pipeline
bash
python pipeline.py

You can also run each stage on its own:

bash
python feature_engineering.py   # build features
python train.py                 # train and evaluate the model
python gen_ai_agent.py          # generate advisory commentary

The SQL files can be run against the SQLite database to explore market trends directly:

bash
sqlite3 gold.db < database.sql
sqlite3 gold.db < queries.sql
How It Works
Store: market data is loaded into a relational SQLite database (database.sql).
Analyse: SQL queries (queries.sql) surface trends and aggregates.
Engineer: feature_engineering.py builds the predictive features.
Model: train.py trains and compares models; Ridge Regression is selected for its stable extrapolation.
Advise: gen_ai_agent.py converts forecasts and signals into strategic commentary.
Orchestrate: pipeline.py ties the stages together.
Disclaimer

This project is for educational and research purposes only. It is not financial advice. Forecasts are model outputs and do not guarantee future performance.

License

Distributed under the MIT License. See LICENSE for details.

Author

Amisha Ashok Das GitHub: @Amisha111
