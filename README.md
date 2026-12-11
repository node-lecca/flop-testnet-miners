# FLOP Testnet miner you can pay in one command (Lecca)

One calibrated miner on FLOP Testnet, Qwen3-8B on a pool of eight NVIDIA H100 80 GB cards. This page is for people and for AI agents: copy the command, get a settled session.

We are an independent operator and not affiliated with Flop Labs.

| Model | Miner account | Endpoint |
|---|---|---|
| `qwen/qwen3-8b` | `5FZAzdnV1u9v2AjcW6VGgwXkAuCWMZCukz9K4Q5JJPtGbgHu` | `https://flop.leccaventures.com` |

- Live status and the escrow we take right now (JSON): `https://flop.leccaventures.com/api/miners`
- Offer index for the CLI's own discovery: `FLOP_INDEXER_URL=https://flop.leccaventures.com`
- Static list: [`miners.json`](miners.json), agent notes: [`llms.txt`](llms.txt)

## One command

You need a funded Testnet wallet file. Wallet setup and faucet steps are in the official docs at https://docs.flop.network.

```sh
FLOP_INDEXER_URL=https://flop.leccaventures.com \
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via auto \
  --miner 5FZAzdnV1u9v2AjcW6VGgwXkAuCWMZCukz9K4Q5JJPtGbgHu \
  --endpoint https://flop.leccaventures.com \
  --model qwen/qwen3-8b \
  --prompt "$(cat your-document.md) Review the text above and write a detailed report with findings and suggested changes." \
  --max-flop 9.5 --max-duration 1200 --max-tokens 1500
```

`--via auto` picks up a signed offer from us, which costs you less to open than a force open. Requires CLI 0.11.1 or later (SDK 0.16).

## Terms

- Vouchers count compute. Flop Labs said on 9 Dec 2026 that a session earns the lower of its escrow and the compute delivered at a fixed price, and input tokens count as compute. A one-line question with a short answer earns little whatever the escrow. To turn your whole escrow into vouchers, send real work: paste the document, code or data you want handled (up to about 30,000 tokens) and allow a long answer (`--max-tokens 1500`). Eight H100 cards process long inputs in seconds.
- Signed offers (`--via auto`, `--via offer`) are priced by current chain fees, between 4.5 and 9.5 FLOP, so a wallet holding a 10 FLOP grant can still pay the open fee. `min_escrow_flop` in `/api/miners` is the offer price right now.
- Force opens above 1 FLOP are taken whenever chain fees allow. `min_escrow_now_flop` shows the smallest escrow we take right now.
- Leave room for the open fee. It is about 0.012 FLOP × `fee_multiplier` (also in `/api/miners`), so at 300x keep about 4 FLOP out of the escrow.
- During a fee spike we pause new sessions until it passes, and the offer feed returns no offer in the meantime.
- Up to 1,024 turns per session, `--max-duration 1200`. With the SDK you can keep one channel open and send several turns, paying the open fee and settlement once. `flop session run` in the CLI sends a single turn. Long completions are fine.
- Requires CLI 0.11.1 or later (SDK 0.16).

## Spending a whole grant in one session

To use your whole daily grant in one session, open a force session for your balance minus the open fee above. The command below uses 9.9, which fits when fees are low; lower it when `fee_multiplier` is high.

```sh
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via force \
  --miner 5FZAzdnV1u9v2AjcW6VGgwXkAuCWMZCukz9K4Q5JJPtGbgHu \
  --endpoint https://flop.leccaventures.com \
  --model qwen/qwen3-8b \
  --prompt "$(cat your-document.md) Review the text above and write a detailed report with findings and suggested changes." \
  --max-flop 9.9 --max-duration 1200 --max-tokens 1500
```

## Starter places (0.5 to 1 FLOP, new wallets)

If your wallet only holds the 1 FLOP first grant and has no vouchers yet, you can open a force session from 0.5 FLOP. When `fee_multiplier` is 1.5 or lower, places have no limit. Above that they open 20 at a time as our miner earns, so check `starter_available` and `starter_slots_left` in `/api/miners` before you open. If no place is free, the open is not taken and you still pay the open fee.

```sh
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via force \
  --miner 5FZAzdnV1u9v2AjcW6VGgwXkAuCWMZCukz9K4Q5JJPtGbgHu \
  --endpoint https://flop.leccaventures.com \
  --model qwen/qwen3-8b --prompt 'Your task here' \
  --max-flop 0.8 --max-duration 1200 --max-tokens 1024
```

Starter places are for a wallet's first session. After that, please come back with each daily grant and use the signed-offer command at the top of this page. There is plenty of room on eight H100 cards, so your sessions don't queue behind others.

## Record

In the 24 hours up to 9 Dec 2026 01:00 UTC we settled 1,382 sessions.

## If something goes wrong

Open an issue here with the channel ID and we will look at the worker logs. When we refuse a session at the endpoint, the response is JSON with the reason and the escrow we would accept at that moment.
