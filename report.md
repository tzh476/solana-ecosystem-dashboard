# Solana Ecosystem Auto-Updating Report

Generated: `2026-12-27T13:14:14+00:00`

## Executive Summary

This report combines live network, validator, market, and TVL signals into a repeatable snapshot. The dashboard can be regenerated with one command and emits the same data as JSON for downstream automation.

## Metrics

| Metric | Value |
| --- | ---: |
| Network health | ok |
| Epoch | 1126 |
| Epoch progress | 41.13% |
| Absolute slot | 486.61M |
| Block height | 464.61M |
| Transactions processed | 573.06B |
| Latest TPS | 1.39K |
| Average TPS, last 24 samples | 1.37K |
| Average slot time, last 24 samples | 216 ms |
| Active validators | 638 |
| Delinquent validators | 53 |
| Delinquent validator ratio | 7.67% |
| Top 10 validator stake share | 25.21% |
| SOL price | $60.43 |
| SOL 24h change | 0.40% |
| Solana TVL | $4.11B |
| Stablecoin supply | $12.73B |
| DEX volume, 24h | $908.11M |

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
