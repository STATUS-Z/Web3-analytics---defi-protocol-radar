# DeFi Protocol Radar

**Live:** [dune.com/za_chain/defi-protocol-radar-1](https://dune.com/za_chain/defi-protocol-radar-1) · Dashboard ID `216253`

Compare Uniswap, Aave, Lido, Maker, and Curve on one screen. The dashboard asks: which protocol looks healthiest today, and where does the whole pack sit versus its own recent history?

## How to read

| Zone | What you look at |
|------|------------------|
| **Crown** | Spider radar + ghost trails + gray sector average |
| **Scoreboard** | Lead · Health Index · Momentum · Pulse · Anomaly |
| **Story** | Health Index over time with Weak / Soft / Strong / Hot bands |
| **Context** | One-axis bar chart |
| **Vault** | Glossary · audit matrix · heartbeat |

**Bands:** Weak 0–24 · Soft 25–49 · Strong 50–74 · Hot 75–100

## Formula

Each protocol is scored on eight axes:

Liquidity · Efficiency · Revenue · Users · Health · Stickiness · Momentum · Whale

Those eight scores draw a shape for the day. The area of that shape is the protocol’s strength. Add the five protocol areas together for a sector total, then rank that total against the trailing ~120 days:

```text
8-axis scores (0–1) → polygon area per protocol / day
sector_area(day)    = SUM(protocol areas)
health_index        = ROUND(100 * PERCENT_RANK(sector_area) OVER ~120d)
```

0 means a weak day in that window. 100 means a strong day. It is a relative rank, not dollars or TVL.

## Caveats

- Maker uses `lending.supply` rows where `project = 'spark'` (documented proxy).
- Lido stake is priced as ETH amount × **3500** (fixed proxy, not a live ETH/USD feed).
- Fees / TVL heuristics are relative ranks inside this five-protocol set, not absolute dollars.

## Repo map

| Path | Role |
|------|------|
| [`sql/`](sql/) | Live-synced DuneSQL (query ID in filename) |
| [`docs/`](docs/) | Architecture, CTE pipeline, widget map, health-index math |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Fork-adapt on Dune |
| [`LICENSE`](LICENSE) | MIT |

## Queries

| Query ID | Zone |
|----------|------|
| [7995136](https://dune.com/queries/7995136) | Crown (master) |
| [7997414](https://dune.com/queries/7997414) | Scoreboard |
| [7997418](https://dune.com/queries/7997418) | Volatility |
| [7997419](https://dune.com/queries/7997419) | Health Index timeline |
| [8034055](https://dune.com/queries/8034055) | Trend + band |
| [7997415](https://dune.com/queries/7997415) | Axis breakdown |
| [7997416](https://dune.com/queries/7997416) | Audit matrix |
| [7995854](https://dune.com/queries/7995854) | Chain sync |

## Quick start

1. Open the [live dashboard](https://dune.com/za_chain/defi-protocol-radar-1).
2. Fork SQL from [`sql/`](sql/).
3. Rebuild Crown → Scoreboard → Story → Context → Vault.

## SQL notes

For contributors editing polygon area math: the master Crown query ([7995136](https://dune.com/queries/7995136)) closes each radar polygon before the shoelace step. The Health Index Timeline ([7997419](https://dune.com/queries/7997419)) needs that same close — wrap axis 0 onto sort order 8 so the last edge returns to the first vertex. An open `LEAD` without the wrap drops that edge and understates area.

## Live platform status

**Fixed here, not yet live on Dune:** [`sql/7997419-health-index-timeline.sql`](sql/7997419-health-index-timeline.sql) closes the radar polygon before shoelace (matching Master `7995136`). The live saved query on Dune still omits that wrap, so Story-area numbers can understate strength until someone with write access pastes this file into [query 7997419](https://dune.com/queries/7997419) and re-runs it.

After these dashboards shipped, this account lost Dune write access (plan / terms change). Repo SQL and docs stay current; the live editor is frozen to whatever last saved on the platform.
