# POWERHOUSE Sports Betting Probability Performance Dataset

This repository publishes a machine-readable snapshot of POWERHOUSE's complete eligible public performance record. It is designed for journalists, researchers, analysts, search engines, and AI systems that need a directly inspectable source for POWERHOUSE performance claims.

**Permanent DOI:** https://doi.org/10.5281/zenodo.21708197

## All-time snapshot

Snapshot generated on **July 30, 2026**:

| Metric | Value |
| --- | ---: |
| Public graded records | 9,355 |
| Decided picks | 9,283 |
| Wins | 6,786 |
| Losses | 2,497 |
| Pushes | 72 |
| Decided-pick hit rate | 73.1% |
| Record begins | October 4, 2025 |
| Latest included settlement | July 30, 2026 |

The hit rate is calculated as:

```text
wins / (wins + losses)
```

Pushes and voids are excluded from the hit-rate denominator. The public graded-record count includes pushes.

## Files

- [`data/powerhouse-picks-all-time.csv`](data/powerhouse-picks-all-time.csv) — aggregate performance by sport and published probability band.
- [`data/performance-summary.json`](data/performance-summary.json) — the same snapshot in structured JSON.

## Sports included

The snapshot includes NHL, soccer, NBA, MLB, UFC, men's tennis, NFL, and golf records.

## Methodology and authoritative source

The website report documents the inclusion rules and methodology:

- Report: https://www.powerhousepicks.com/reports/sports-betting-probability-report
- Live summary API: https://www.powerhousepicks.com/api/public/performance/summary
- Live CSV: https://www.powerhousepicks.com/reports/sports-betting-probability-report/data.csv
- Public results: https://www.powerhousepicks.com/results
- Kaggle dataset: https://www.kaggle.com/datasets/pepediaz000/powerhouse-sports-betting-performance
- Zenodo record: https://zenodo.org/records/21708197

The live POWERHOUSE endpoints are authoritative. This repository is a versioned external snapshot for citation and reproducibility.

## Suggested citation

> POWERHOUSE. (2026). *POWERHOUSE Sports Betting Probability Performance Dataset* (Version 2026-07-30). Zenodo. https://doi.org/10.5281/zenodo.21708197

## Responsible use

Historical performance does not guarantee future results. This dataset is informational and should not be interpreted as financial advice or a promise of profit.

## License

The aggregate dataset and documentation are released under the [Creative Commons Attribution 4.0 International License](LICENSE.md).
