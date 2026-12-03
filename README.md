# eth-mre-data

Data produced by [eth-mre](https://github.com/md-dan1/eth-mre). See that repo for the source code and metric definitions.

## Contents

- `data_2025-10_to_2026-03/`: per-block metrics (`ttv_*`, `mre_*`, `asp_*`) for Oct 2025 to Mar 2026
  - `volume.csv`: metric values
  - `volume_marginal.csv`: marginal values
  - `volume_daily_avg.csv`, `volume_marginal_daily_avg.csv`: per-day (UTC) means of the two files above, with `n_blocks`, `first_block` and `last_block` per day
- `timings/`: per-block computation times (ms) for the Pectra and Fusaka forks, plus summary stats in `timing_stats.csv`
- `top_coins_by_tx_count.txt`: top 20 assets per period by transaction count

CSV files use `;` as separator. The large CSVs are stored with Git LFS (`git lfs pull`).

## Columns

Each column is named `<metric>_<delta>`, where `delta` is the window size in blocks.

| Prefix | Metric |
|---|---|
| `ttv` | Total transferred value: raw sum of all transfers, no netting |
| `asp` | Cumulative wealth gain: net balance per address, sum of the positive balances |
| `mre` | Max reorg exposure: net balance per address as in `asp`, evaluated on every suffix of the window that starts at an epoch boundary (from the full window down to the current epoch alone); the value is the largest of these gains |

`ttv_1` is the plain per-block volume. Because an `mre` window counts epochs, it holds a varying number of blocks: `mre_32` covers only the running epoch, so expect a sawtooth along the epoch boundaries.

## Reading the marginals

- `ttv`: the marginal column repeats the window total.
- `mre`, `asp`: the change caused by the new block only. Evicting old blocks from the window is not included, so the cumulative sum of the marginals is **not** the absolute value, and a marginal can be negative.
