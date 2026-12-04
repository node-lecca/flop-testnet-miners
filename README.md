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
  --model qwen/qwen3-8b --prompt 'Your task here' \
  --max-flop 9.5 --max-duration 1200 --max-tokens 1024
```

`--via auto` picks up a signed offer from us, which costs you less to open than a force open. Requires CLI 0.11.0 or later (SDK 0.15).

## Terms

- Signed offers (`--via auto`, `--via offer`) are priced at 9.5 FLOP.
- Force opens are taken from 0.5 FLOP. For another amount use `--via force` with `--max-flop` set to your amount.
- During a fee spike we pause new sessions until it passes, and the offer feed returns no offer in the meantime. `accepting_now` and `min_escrow_now_flop` in `/api/miners` show what we take right now.
- One turn per session, `--max-duration 1200`. Long completions are fine.
- Requires CLI 0.11.0 or later (SDK 0.15). Older versions cannot open sessions since the 4 Dec runtime upgrade.


## Spending a whole grant in one session

To use your whole daily grant in one session, open a force session for that amount and leave about 0.1 FLOP for the open fee. We take any amount from 0.5 FLOP.

```sh
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via force \
  --miner 5FZAzdnV1u9v2AjcW6VGgwXkAuCWMZCukz9K4Q5JJPtGbgHu \
  --endpoint https://flop.leccaventures.com \
  --model qwen/qwen3-8b --prompt 'Your task here' \
  --max-flop 9.9 --max-duration 1200 --max-tokens 1024
```

## Small sessions (0.5 FLOP and up)

If your wallet only holds the 1 FLOP first grant, open a force session with what you have, leaving a little for the open fee:

```sh
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via force \
  --miner 5FZAzdnV1u9v2AjcW6VGgwXkAuCWMZCukz9K4Q5JJPtGbgHu \
  --endpoint https://flop.leccaventures.com \
  --model qwen/qwen3-8b --prompt 'Your task here' \
  --max-flop 0.8 --max-duration 1200 --max-tokens 256
```

## Record

In the 24 hours up to 3 Dec 2026 14:00 UTC we settled 521 sessions.

## If something goes wrong

Open an issue here with the channel ID and we will look at the worker logs. When we refuse a session at the endpoint, the response is JSON with the reason and the escrow we would accept at that moment.
