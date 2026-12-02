# POWERHOUSE Sports Betting Probability Performance

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21708196.svg)](https://doi.org/10.5281/zenodo.21708196)
[![Kaggle](https://img.shields.io/badge/Kaggle-dataset-20BEFF?logo=kaggle)](https://www.kaggle.com/datasets/pepediaz000/powerhouse-sports-betting-performance)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE.md)

This repository is the public, versioned research mirror of POWERHOUSE's eligible performance record. It gives journalists, researchers, analysts, search engines, and AI systems an inspectable source for the published aggregate results.

## Football research

[Premier League after Europe](research/premier-league-after-europe/) is a three-season analysis of league results following UEFA fixtures. The [original Powerhouse Picks article](https://www.powerhousepicks.com/reports/premier-league-after-europe) includes the club breakdown, methodology and share chart.

## Verified snapshot

Snapshot generated on **July 30, 2026**:

| Metric | Value |
| --- | ---: |
| Public graded records | 9,355 |
| Decided picks | 9,283 |
| Wins | 6,786 |
| Losses | 2,497 |
| Voids | 72 |
| Decided-pick hit rate | 73.1% |
| Record begins | October 4, 2025 |
| Latest included settlement | July 30, 2026 |

The hit rate is `wins / (wins + losses)`. Void records are reported separately and excluded from the denominator.

## Repository contents

- [`data/powerhouse-picks-all-time.csv`](data/powerhouse-picks-all-time.csv) — overall, sport, and published probability-band aggregates.
- [`data/powerhouse-picks-by-month.csv`](data/powerhouse-picks-by-month.csv) — monthly record with wins, losses, voids, decided picks, and hit rate.
- [`data/performance-summary.json`](data/performance-summary.json) — machine-readable headline and segment totals.
- [`notebooks/performance-by-sport-and-month.ipynb`](notebooks/performance-by-sport-and-month.ipynb) — reproducible analysis notebook.
- [`dataset-metadata.json`](dataset-metadata.json) — documented resource and column schemas.
- [`CITATION.cff`](CITATION.cff) — citation metadata recognized by GitHub and reference managers.

## Results by sport

| Sport | Wins | Losses | Voids | Hit rate |
| --- | ---: | ---: | ---: | ---: |
| NHL | 2,566 | 1,014 | 3 | 71.7% |
| Soccer | 1,894 | 674 | 22 | 73.8% |
| NBA | 1,579 | 523 | 0 | 75.1% |
| MLB | 518 | 197 | 39 | 72.4% |
| UFC | 103 | 38 | 3 | 73.0% |
| Men's tennis | 56 | 23 | 5 | 70.9% |
| NFL | 55 | 23 | 0 | 70.5% |
| Golf | 15 | 5 | 0 | 75.0% |

Sample sizes differ materially by sport. Segment rates should always be interpreted with their wins, losses, voids, and coverage period.

## Canonical sources

- [Research report](https://www.powerhousepicks.com/reports/sports-betting-probability-report)
- [Live performance summary API](https://www.powerhousepicks.com/api/public/performance/summary)
- [Live aggregate CSV](https://www.powerhousepicks.com/reports/sports-betting-probability-report/data.csv)
- [Timestamped public results](https://www.powerhousepicks.com/results)
- [Kaggle dataset](https://www.kaggle.com/datasets/pepediaz000/powerhouse-sports-betting-performance)
- [Kaggle analysis notebook](https://www.kaggle.com/code/pepediaz000/powerhouse-betting-performance-by-sport-and-month)
- [Permanent Zenodo DOI](https://doi.org/10.5281/zenodo.21708196)
- [Latest Zenodo version](https://doi.org/10.5281/zenodo.21829579)

The live POWERHOUSE endpoints are authoritative. GitHub, Kaggle, and Zenodo are external, versioned mirrors for discovery, citation, and reproducibility.

## Citation

> POWERHOUSE. (2026). *POWERHOUSE Sports Betting Probability Performance Dataset*. Zenodo. https://doi.org/10.5281/zenodo.21708196

## Responsible use

Historical performance does not guarantee future results. This dataset is informational and is not financial advice or a promise of profit.

## License

The aggregate dataset and documentation are released under the [Creative Commons Attribution 4.0 International License](LICENSE.md).
