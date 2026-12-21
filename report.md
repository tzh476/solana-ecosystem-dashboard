# Solana Ecosystem Auto-Updating Report

Generated: `2026-12-21T05:37:48+00:00`

## Executive Summary

This report combines live network, validator, market, and TVL signals into a repeatable snapshot. The dashboard can be regenerated with one command and emits the same data as JSON for downstream automation.

## Metrics

| Metric | Value |
| --- | ---: |
| Network health | ok |
| Epoch | 1120 |
| Epoch progress | 57.17% |
| Absolute slot | 484.09M |
| Block height | 462.09M |
| Transactions processed | 572.12B |
| Latest TPS | 1.20K |
| Average TPS, last 24 samples | 1.25K |
| Average slot time, last 24 samples | 217 ms |
| Active validators | 642 |
| Delinquent validators | 45 |
| Delinquent validator ratio | 6.55% |
| Top 10 validator stake share | 25.22% |
| SOL price | $58.96 |
| SOL 24h change | -0.37% |
| Solana TVL | $4.04B |
| Stablecoin supply | $12.75B |
| DEX volume, 24h | $884.52M |

## Anomaly Flags

- **watch / validator_delinquency**: Validator delinquency is above 5%.

## Automation Notes

- The same script refreshes JSON, Markdown, and HTML outputs.
- Solana RPC data covers live chain health, epoch, recent performance, validators, and supply.
- CoinGecko and DeFiLlama provide price, TVL, stablecoin-supply, and DEX-volume context outside the validator/runtime layer.
- Independent external sources fetch concurrently with per-request timeouts; calls to one public RPC stay ordered to avoid rate-limit failures.
- Thresholds are intentionally simple and visible so reviewers can tune them without reverse-engineering the pipeline.

## Source URLs

- solana_rpc: https://api.mainnet-beta.solana.com
- coingecko_price: https://api.coingecko.com/api/v3/simple/price?ids=solana&vs_currencies=usd&include_24hr_change=true
- defillama_sol_price_fallback: https://coins.llama.fi/prices/current/coingecko:solana
- defillama_chains: https://api.llama.fi/v2/chains
- defillama_solana_dex_volume: https://api.llama.fi/overview/dexs/solana?excludeTotalDataChart=true&excludeTotalDataChartBreakdown=true
- defillama_solana_stablecoins: https://stablecoins.llama.fi/stablecoincharts/Solana
