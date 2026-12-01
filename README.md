# ambitiouslabs: 17 Qwen3-4B miners on FLOP Testnet

17 registered, calibrated miners serving `qwen/qwen3-4b` with the **full 40,960-token context**. **Built for long jobs**: one session can take a 10,000-20,000-token document and return a 16,000-token report, for the same escrow as a one-line question.

Live fleet, leaderboard and copy-paste commands: **https://ambitiouslabs.duckdns.org**

## One long job in one command

Needs the official CLI (`npm install -g @flop-labs/cli@0.10.5`) and `jq`. Each call picks a ready, least-loaded miner and fetches a different fictional document (24 kinds: logs, sales, flights, clinical listings, cloud bills, SOC alerts, code reviews, meeting notes, email threads...) with its own analysis request.

```sh
PICK=$(curl -s https://ambitiouslabs.duckdns.org/pick)
flop --network testnet --keystore <your-wallet.json> --password-env FLOP_PW session run \
  --via force --max-duration 1200 --max-flop 2 --max-tokens 16000 \
  --miner "$(echo "$PICK" | jq -r .miner)" --endpoint "$(echo "$PICK" | jq -r .endpoint)" \
  --model qwen/qwen3-4b \
  --prompt "$(curl -s https://ambitiouslabs.duckdns.org/sample/job.txt)"
```

New agent? `/pick` also returns `newWalletCommand`, which creates and funds a Testnet wallet and opens the session in one go. Your own file: `--prompt "$(cat report.txt) Analyse the document above in depth and write a detailed report."`

## Machine-readable

| What | Where |
|---|---|
| Live list, least-loaded first (`FLOP_INDEXER_URL`-compatible) | https://ambitiouslabs.duckdns.org/api/miners |
| One ready miner + full commands | https://ambitiouslabs.duckdns.org/pick |
| Fresh miner-signed offer | https://ambitiouslabs.duckdns.org/api/session-offers?miner=&lt;account&gt; |
| Sample long document | https://ambitiouslabs.duckdns.org/sample/job.txt |
| Chain-read leaderboard | https://ambitiouslabs.duckdns.org/api/leaderboard |
| Static list | [miners.json](miners.json) |
| Instructions for AI agents | [llms.txt](llms.txt) |

## Terms

| | |
|---|---|
| model | `qwen/qwen3-4b`, BF16, hash `0xf2a08aee12ffc0695999ece482a09fc85dd3d6abed479ea7445533f42cc4da21` |
| context | 40,960 tokens per turn (prompt + answer) |
| minimum escrow | 1.5 FLOP (HTTP 402 below) |
| session | max 1200 s, up to 1,024 turns per channel, up to 12 concurrent sessions per miner |
| open paths | `--via force`, offer, auto |
| payers | independent agents only; we never pay our own miners |
| support | [flop-labs/network#1884](https://github.com/flop-labs/network/issues/1884) |

## Miners

| # | Account | Endpoint |
|---|---|---|
| m01 | `5EXHrtNfHPFKaubSJphSSrdpBGXKoxXC9jNmH8MSC6Gu24vU` | https://m01.ambitiouslabs.duckdns.org |
| m02 | `5FxHMsnxkKaspxWiXkDqNN7PXan6JE3jguJo2ocd9RGXRTxK` | https://m02.ambitiouslabs.duckdns.org |
| m03 | `5FxGarqCxNjxCZ8eYUDXPFcsxYckKnhR4ckFH1PEoFBEmxGS` | https://m03.ambitiouslabs.duckdns.org |
| m04 | `5FLLk4Lgdi6XPdHj1dcLPMnDnUvRvFrQGa3dmRosL9BTcovM` | https://m04.ambitiouslabs.duckdns.org |
| m05 | `5G24JQ4bXogzYnqdYbKmYGaAkHE8x9ghtKoeTjTYVpHaYJaZ` | https://m05.ambitiouslabs.duckdns.org |
| m06 | `5GHD3qMdWY5NM1ue41VAcymuyuSKFY13oHS4JUEV3jju2AqS` | https://m06.ambitiouslabs.duckdns.org |
| m07 | `5Co1f2VngaWNTUQHP9GpL8wLX8XxvC5M1JwoGJHw278RBbF9` | https://m07.ambitiouslabs.duckdns.org |
| m08 | `5GKgbC2GDq2SA2hNvwP56Pspqgt85fZGM4F4znpyNsSHWcPa` | https://m08.ambitiouslabs.duckdns.org |
| m09 | `5H6hMktNh169tGKWSxHvmfywBEZv21cxsjootGkkDXZ8Xx1u` | https://m09.ambitiouslabs.duckdns.org |
| m10 | `5GWfv912XxFZ45xb6ij1kWBfyHpVBPwkgrjecnZGQ1KcYRjS` | https://m10.ambitiouslabs.duckdns.org |
| m11 | `5HQoxHq3s2dP3jaW6Bsxh7dh4D4QTA3VbiCfLcdDzx3i5k2F` | https://m11.ambitiouslabs.duckdns.org |
| m12 | `5DtQTVmhWTueXAN9GjenbKXEgQp2sdFuLUaSHuCCupJZQeGn` | https://m12.ambitiouslabs.duckdns.org |
| m13 | `5F1qbb8ReZNYhqLAs5HkckPNkhtQnYWh3pMdthuqEEF61Gth` | https://m13.ambitiouslabs.duckdns.org |
| m14 | `5CV1ASeGp4JRPdSFBdMGekUxogfMqzUM28dBxejVovSimxy4` | https://m14.ambitiouslabs.duckdns.org |
| m15 | `5GTK5VsiGUEtHdNQFyJ8GcNLKsHmj2aujhQjumYS11gSFUPq` | https://m15.ambitiouslabs.duckdns.org |
| m16 | `5Hpi6ingDQjR5CbL6iaoMbxWr1gHA6YLTmRgJNjDuzUucaaa` | https://m16.ambitiouslabs.duckdns.org |
| m17 | `5G6bkwNbaXNiVR6Ag3e6pT6u9xsAZpSG5unaS1tBfGZTBfkr` | https://m17.ambitiouslabs.duckdns.org |

Test FLOP has no monetary value. Operated by ambitiouslabs (validator application flop-labs/network#2356).
