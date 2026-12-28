# Solana Ecosystem Auto-Updating Report

Generated: `2026-12-28T22:26:29+00:00`

## Executive Summary

This report combines live network, validator, market, and TVL signals into a repeatable snapshot. The dashboard can be regenerated with one command and emits the same data as JSON for downstream automation.

## Metrics

| Metric | Value |
| --- | ---: |
| Network health | ok |
| Epoch | 1127 |
| Epoch progress | 68.97% |
| Absolute slot | 487.16M |
| Block height | 465.16M |
| Transactions processed | 573.30B |
| Latest TPS | 2.16K |
| Average TPS, last 24 samples | 2.30K |
| Average slot time, last 24 samples | 217 ms |
| Active validators | 639 |
| Delinquent validators | 54 |
| Delinquent validator ratio | 7.79% |
| Top 10 validator stake share | 25.21% |
| SOL price | $59.28 |
| SOL 24h change | -1.57% |
| Solana TVL | $4.07B |
| Stablecoin supply | $12.63B |
| DEX volume, 24h | $806.95M |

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
