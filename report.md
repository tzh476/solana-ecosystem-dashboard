# Solana Ecosystem Auto-Updating Report

Generated: `2026-12-23T05:58:39+00:00`

## Executive Summary

This report combines live network, validator, market, and TVL signals into a repeatable snapshot. The dashboard can be regenerated with one command and emits the same data as JSON for downstream automation.

## Metrics

| Metric | Value |
| --- | ---: |
| Network health | ok |
| Epoch | 1122 |
| Epoch progress | 43.19% |
| Absolute slot | 484.89M |
| Block height | 462.89M |
| Transactions processed | 572.43B |
| Latest TPS | 980.48 |
| Average TPS, last 24 samples | 1.43K |
| Average slot time, last 24 samples | 216 ms |
| Active validators | 641 |
| Delinquent validators | 49 |
| Delinquent validator ratio | 7.10% |
| Top 10 validator stake share | 25.03% |
| SOL price | $58.35 |
| SOL 24h change | 2.87% |
| Solana TVL | $4.03B |
| Stablecoin supply | $12.77B |
| DEX volume, 24h | $1.26B |

## Anomaly Flags

- **watch / latest_tps**: Latest TPS is below 1,000.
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
