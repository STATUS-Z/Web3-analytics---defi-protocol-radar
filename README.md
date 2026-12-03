# DeFi Protocol Radar

**Live:** [dune.com/za_chain/defi-protocol-radar-1](https://dune.com/za_chain/defi-protocol-radar-1) · Dashboard ID `216253`

Compare **Uniswap, Aave, Lido, Maker, and Curve** on one screen: eight axes, ghost trails, a 0–100 Health Index, and an audit vault.

> Collapse the Dune sidebar. Dark mode recommended.

## What this answers in 5 seconds

> Which protocol is healthiest right now, and is the set Weak / Soft / Strong / Hot vs its own recent history?

## How to read

| Zone | What you look at |
|------|------------------|
| **Crown** | Spider radar + ghosts + gray sector average |
| **Scoreboard** | Lead · Health Index · Momentum · Pulse · Anomaly |
| **Story** | Health Index over time + Weak/Soft/Strong/Hot bands |
| **Context** | One-axis bar chart |
| **Vault** | Glossary · audit matrix · heartbeat |

**Bands:** Weak 0–24 · Soft 25–49 · Strong 50–74 · Hot 75–100

**Formula**

```text
sector_area(day) = SUM(protocol radar shoelace areas)
health_index     = ROUND(100 * PERCENT_RANK() OVER (ORDER BY sector_area), 0)
```

**Geometry note:** Master pipeline (`7995136`) closes each radar polygon before shoelace. Health Index Timeline (`7997419`) must do the same — wrap axis 0 onto sort order 8 so the last edge returns to the first vertex. Open `LEAD` without wrap drops that edge.

**Data caveats**

- Maker uses `lending.supply` rows where `project = 'spark'` (documented proxy).
- Lido stake is priced as ETH amount × **3500** (fixed proxy, not live ETH/USD).
- Fees / TVL heuristics are **relative ranks inside this five-pack**, not absolute dollars.

## Repo map

| Path | Role |
|------|------|
| [`sql/`](sql/) | Live-synced DuneSQL (query ID in filename) |
| [`docs/`](docs/) | Architecture, CTE pipeline, widget map, health-index math |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Fork-adapt on Dune |
| [`LICENSE`](LICENSE) | MIT |

## Queries (live)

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
4. Set series colors in the Dune UI (SQL stays number-only).

