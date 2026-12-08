# BTC Tomorrow: Sharpest Price Call Wins

[![make.fun](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94?utm_source=github&utm_medium=referral&utm_campaign=bounty)
[![rank](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/dian566/btc-tomorrow-call/rank.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)
[![reward](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/dian566/btc-tomorrow-call/reward.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)

Entry for the [BTC Tomorrow: Sharpest Price Call Wins](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94) bounty on make.fun.

A small program that writes tomorrow's BTC call — direction, key catalyst, and an exact invalidation level — in one or two sentences.

**Entry (189 characters):**

> BTC grinds higher tomorrow toward $49,500 as the pre-FOMC rate-cut bid extends the reclaim of $46,500 after a 10% bounce off the $43k low. The call is dead on an hourly close below $46,500.

`main.ts` (Node 22) writes the call to `/output/entry.txt` (program/v1 harness). The market snapshot is baked in from live CoinGecko data captured at build time (8 Dec 2026 ~07:10 WIB: BTC $47,474, +2.16% in 24h, 24h range $43,042–$48,563); the program derives the call from that snapshot with explicit rules and validates the thesis before writing.

## Run

```sh
node main.ts
cat /output/entry.txt
```
