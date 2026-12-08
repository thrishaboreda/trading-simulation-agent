# Trading Simulation Agent

A multi-agent trading simulation application built with CrewAI, Python, Gradio, and automated testing.

## Live Demo

https://trading-simulation-agent.onrender.com

## Overview

This project demonstrates a multi-agent software engineering workflow where specialized AI agents collaborate to design, build, test, and validate a trading simulation application.

The application allows users to:

- Create a trading account
- Deposit and withdraw funds
- Buy and sell simulated stocks
- View portfolio value and holdings
- Track profit and loss
- View transaction history
- Prevent invalid trades such as overspending or selling unavailable shares

## Multi-Agent Workflow

The project uses specialized agents for different software engineering responsibilities:

- Engineering Lead — prepares the system design
- Backend Engineer — implements the Python backend
- Frontend Engineer — builds the Gradio interface
- Test Engineer — creates and runs automated tests

## Tech Stack

- Python
- CrewAI
- Gradio
- Docker / sandboxed execution
- unittest
- uv
- Render
- GitHub

## Supported Stocks

The simulation currently uses fixed test prices for:

- AAPL
- TSLA
- GOOGL

## Project Structure

- `account_backend.py` — trading and account management logic
- `app.py` — Gradio web interface
- `test_account_backend.py` — backend unit tests
- `run_tests.py` — test runner
- `design.md` — generated engineering design
- `test_summary.md` — testing summary
- `pyproject.toml` — project dependencies
- `uv.lock` — dependency lock file

## Run Locally

Install dependencies:

```bash
uv sync
```

Run the application:

```bash
uv run python app.py
```

Run tests:

```bash
uv run python run_tests.py
```

## Deployment

The application is deployed on Render.

Live application:

https://trading-simulation-agent.onrender.com

## Learning Outcome

This project demonstrates how AI agents can collaborate across software engineering roles to move from requirements to system design, implementation, UI development, testing, and deployment.

## Note

This project was developed as part of hands-on learning and experimentation with multi-agent AI engineering workflows.
