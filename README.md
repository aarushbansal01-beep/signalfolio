# Signalfolio

[Open the live dashboard](https://signalfolio.streamlit.app/)

Signalfolio is a local-first workspace for researching portfolios across 50 large-cap U.S. stocks. It combines historical prices and company fundamentals with machine-learning signals, portfolio optimization, and paper trading.

## What you can do

| View | What it shows |
| --- | --- |
| Portfolio | Set capital, risk profile, signal threshold, and prediction horizon. Explore sector exposure, export holdings as CSV, and simulate orders. |
| Models | Compare logistic regression, random forest, histogram gradient boosting, and a neural network on a time-ordered test set. |
| Backtest | Compare cumulative returns and drawdowns for the ML strategy, an equal-weight benchmark, and a momentum baseline. |
| Advisor chat | Ask about allocations, model scores, trading signals, and company fundamentals. |
| Lambda simulator | Invoke the AWS Lambda handler locally with a JSON event. |

## Run locally

With Python 3.11 or later, run these commands from the project directory.

```bash
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS and Linux. Then install the dependencies and start Streamlit.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open [http://localhost:8501](http://localhost:8501). The first model fit can take a few minutes. Each browser session keeps its own model and paper-trade ledger. Changing the prediction horizon retrains the model.

The app uses the bundled CSVs by default and needs no cloud credentials. To try a fresh download, open **Data and integrations** in the sidebar and select **Refresh data and retrain**. The loader falls back to simulated market data if Yahoo Finance is unavailable. The app displays the current data source above the workspace tabs.

## Command line and tests

```bash
python cli.py --capital 100000 --risk moderate --chat
python -m unittest discover -s tests -v
```

Use `--execute` to simulate orders from the CLI or `--ask-keys` to enter optional integration credentials. See the [deployment guide](docs/DEPLOYMENT.md) for AWS Lambda and Lex, Google Cloud Functions and Dialogflow, and Azure Functions. Use [.env.example](.env.example) as a template for local configuration.

## Project layout

| Path | Contents |
| --- | --- |
| [app.py](app.py) | Streamlit dashboard |
| [cli.py](cli.py) | Command-line interface and interactive advisor |
| [src/](src/) | Data ingestion, features, classifiers, optimizer, backtest, and chat |
| [data/](data/) | Bundled prices and fundamentals |
| [notebooks/](notebooks/) | Research notebook |
| [outputs/](outputs/) | Example charts from the original project |
| [cloud/](cloud/) | Serverless handlers and bot definitions |

Signalfolio is for research and paper trading. Model estimates depend on the data and settings, and backtest returns describe a simulation.

Based on [Dev-007-Dev/AI-Robo-Advisor](https://github.com/Dev-007-Dev/AI-Robo-Advisor).
