# Experiment Lab — Inference and Power

[![Windows app](https://img.shields.io/badge/Windows-desktop%20app-blue.svg)](../../releases)
[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

> A complete experiment toolkit: t-tests, ANOVA, chi-square, bootstrap intervals, Bayesian updates, Monte Carlo and sample-size planning.

A **complete desktop application** from the StatLab family. It merges 7 analysis
workflows into one local browser dashboard: choose a module, paste or upload data, run the
analysis, and open a printable HTML report. Everything runs on your machine — no cloud,
no account, no internet connection required.

**Author:** S M Nazmuz Sakib · **Email:** sakibpedia@gmail.com

## Use cases

1. **A/B test readout** — run t-tests and ANOVA on variant metrics without leaving the dashboard.
2. **Survey validation** — check category counts with chi-square and bootstrap a confidence interval.
3. **Conversion modelling** — update a Beta-Binomial posterior with observed successes and trials.
4. **Study design** — compute required sample size for a target effect, power and significance level.

## Download and run

1. Download `experiment-lab.exe` from the [Releases](../../releases) page.
2. Double-click it. A terminal window prints the dashboard address.
3. Open **http://127.0.0.1:8765** in your browser (or run `experiment-lab.exe -open` to launch it automatically).
4. Pick a module, paste data into the input box, press **Run analysis**, then **Open report**.

The app is a native Windows executable with an embedded web interface — no Python, no
installer, no external DLLs.

## Included modules

| `ttest` | One-sample t-test — First value is the hypothesised mean, remaining values are the sample |
| `anova` | One-way ANOVA — CSV rows of group,value |
| `chisq` | Chi-square fit — Comma-separated category counts |
| `bootstrap` | Bootstrap interval — Resampled 95% confidence interval for a mean |
| `bayes` | Bayesian posterior — successes,trials,alpha,beta |
| `montecarlo` | Monte Carlo — Estimate pi with a seeded simulation |
| `power` | Power analysis — effect,alpha,power to sample size per group |

## Sample data

Each module ships with sample data that loads automatically when selected, so the
application is usable immediately after download.

## Screenshot

![Experiment Lab — Inference and Power dashboard](docs/preview.png)

## Demo

[StatLab demo video](docs/demo.mp4)

## Build from source

```bash
go test ./...
go build -o experiment-lab.exe .
```

## Testing

`main_test.go` verifies every bundled module end to end through the JSON API, plus core
statistical functions. Run `go test ./...`.

## License and contact

MIT © S M Nazmuz Sakib (2026) · sakibpedia@gmail.com

