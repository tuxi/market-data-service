# market-data-service (`marketd`)

The **data layer** of the AI-native trading architecture — the concrete form of
the "Flux-Workflow Output" box. It hosts a fixed [flux-workflow] DAG
(`market_context_v1`), drives it on a schedule, writes **immutable point-in-time
market-context snapshots**, and serves them to consumers (Trade-Agent, backtests,
dashboards).

Design: `docs/market-data-service-v0.1.md` in the trade-agent repo.

## What it is (and is not)

- **Deterministic, not agentic.** It uses flux-workflow (durable execution of a
  *predefined* DAG). No LLM anywhere. DAG in the data layer; the loop (cognition)
  lives in Trade-Agent.
- Market **data collection legitimately lives here** — exchange endpoints, rate
  limits, indicator math. Trade-Agent must not fetch data; it reads snapshots.
- It does **not** make decisions, hold accounts, or place orders.

## The DAG (`market_context_v1`)

```
start → fetch → { indicators, signals, news } → assemble → end
```

`fetch` pulls OHLCV (Binance public klines, or an offline stub); the three
analysis nodes run in parallel; `assemble` builds the context snapshot.

## Run

```sh
# One offline cycle (no network), print the snapshots:
go run ./cmd/marketd --source stub --once

# Serve real Binance data, refreshing every minute:
go run ./cmd/marketd --symbols BTCUSDT,ETHUSDT --interval 1h --tick 1m

# Read the latest context:
curl 'http://localhost:8080/v1/market-context?symbol=BTCUSDT&interval=1h'
# Point-in-time (backtest):
curl 'http://localhost:8080/v1/market-context?symbol=BTCUSDT&at=2026-07-07T00:00:00Z'
```

## Layout

```
cmd/marketd/            entrypoint (flags, scheduler + HTTP wiring, --once)
internal/marketdata/
  fetch.go              OHLCV fetchers (Binance + offline stub) + candle parsing
  tools.go              the 5 flux-workflow tools + indicator math (MA/RSI/ATR)
  workflow.go           market_context_v1 DAG definition
  pipeline.go           embeds flux runtime; RunOnce → parse output → snapshot
  store.go              market_context_snapshots (SQLite, append-only)
  scheduler.go          ticker driving the pipeline per (symbol, interval)
  api.go                GET /v1/market-context, /v1/health
```

## Status / next

- v0.1 skeleton: pipeline + snapshots + scheduler + HTTP read API.
- **Next:** an MCP server exposing `market_get_context`, so Trade-Agent lists it
  in `.mcp.json` and gets the tool with zero code (docs §8). Until then, a thin
  HTTP client can bridge it.

[flux-workflow]: https://github.com/tuxi/flux-workflow
# market-data-service
