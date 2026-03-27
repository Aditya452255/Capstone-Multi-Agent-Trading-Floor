# Agentic Trading Floor (MCP)

A multi-agent trading simulation built with Python, MCP servers, and OpenAI Agents.

The project runs a set of trader agents with distinct investing styles. Each trader can:
- research markets and news,
- query market/account tools via MCP,
- execute buy/sell decisions,
- persist account state in SQLite,
- surface activity in a Gradio dashboard.

## Features

- Multi-trader orchestration loop (`trading_floor.py`)
- Agent + tool execution (`traders.py`)
- MCP tool servers:
  - account operations (`accounts_server.py`)
  - market data (`market_server.py`)
  - push notifications (`push_server.py`)
- Persistent storage in SQLite (`accounts.db` via `database.py`)
- Live dashboard with account performance and logs (`app.py`)
- Strategy reset utility (`reset.py`)

## Project Structure

- `trading_floor.py`: scheduler that runs all traders periodically.
- `traders.py`: trader/researcher agent logic and MCP integration.
- `app.py`: Gradio dashboard for portfolio/log monitoring.
- `accounts.py`: account model, transactions, PnL, persistence hooks.
- `database.py`: SQLite initialization and read/write functions.
- `market.py`: market data abstraction (Polygon API or fallback prices).
- `accounts_server.py`: MCP server exposing account tools/resources.
- `market_server.py`: MCP server exposing market lookup tool.
- `push_server.py`: MCP server to send Pushover notifications.
- `reset.py`: resets strategies and account state for default traders.
- `mcp_params.py`: MCP server startup definitions used by agents.

## Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (recommended package manager/runner)
- Node.js + npm (required for MCP servers launched with `npx`)

## Setup

1. Clone and enter the repository.
2. Install dependencies:

```bash
uv sync
```

3. Create a `.env` file in the repository root.

## Environment Variables

Minimum useful variables:

- `OPENAI_API_KEY`: required when using OpenAI models.
- `RUN_EVERY_N_MINUTES`: scheduler interval (default `60`).
- `RUN_EVEN_WHEN_MARKET_IS_CLOSED`: `true`/`false` (default `false`).
- `USE_MANY_MODELS`: `true`/`false` to use mixed model set.

Market data options:

- `POLYGON_API_KEY`: enable Polygon market data.
- `POLYGON_PLAN`: `paid`, `realtime`, or unset/basic behavior.

Optional model provider keys (if those models are selected):

- `DEEPSEEK_API_KEY`
- `GOOGLE_API_KEY`
- `GROK_API_KEY`
- `OPENROUTER_API_KEY`

Optional search + notifications:

- `BRAVE_API_KEY` (researcher search MCP)
- `PUSHOVER_USER`
- `PUSHOVER_TOKEN`

## Running the Project

Initialize/reset trader accounts before first run:

```bash
uv run reset.py
```

Start the trading scheduler:

```bash
uv run trading_floor.py
```

Start the dashboard (optional, in another terminal):

```bash
uv run app.py
```

## Typical Workflow

1. Configure `.env` values.
2. Reset accounts with `uv run reset.py`.
3. Run scheduler with `uv run trading_floor.py`.
4. Open dashboard via `uv run app.py`.
5. Observe balances, holdings, trades, and logs over time.

## Notes

- State is persisted in local SQLite (`accounts.db`).
- If no Polygon key is configured, market prices fall back to randomized values.
- Some MCP servers are launched with `uvx` and `npx`; ensure both are available.
- Notebook files are for experimentation and are intentionally excluded from core workflow.

## Troubleshooting

- Missing command errors (`uvx`/`npx`): install uv and Node.js.
- Empty/failed model responses: verify provider API keys in `.env`.
- No notifications: verify `PUSHOVER_USER` and `PUSHOVER_TOKEN`.
- Market lookup failures: verify `POLYGON_API_KEY` and `POLYGON_PLAN`.

## Security

- Never commit secrets from `.env`.
- Keep API keys and tokens local only.

## License

Add your preferred license (for example MIT) before publishing.
