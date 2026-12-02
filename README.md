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

`--via auto` picks up a signed offer from us, which costs you less to open than a force open. Requires CLI 0.10.5 or later.

## Terms

- **8 FLOP or more** is taken even when chain fees are high. We accept first and settle once fees come down, so you can still use a full daily grant on a busy day. 9.5 FLOP or more is the size we recommend.
- **3.5 to 8 FLOP** is taken while chain fees are near normal. When fees are high we hold the open for a few minutes; if they do not come down, the open expires and your escrow comes back.
- **Under 3.5 FLOP** we cannot serve without a loss, sorry. The one exception is the starter session below.
- One turn per session, `--max-duration 1200`. Long completions are fine.
- Signed offers (`--via auto`, `--via offer`) are priced at 9.5 FLOP. For a smaller session use `--via force` with `--max-flop` set to your amount.

`min_escrow_now_flop` in `/api/miners` is the smallest escrow we take at this moment.

## Starter session (0.5 to 1 FLOP, first trade only, settles slowly)

If your wallet holds nothing but the 1 FLOP first grant and has no vouchers yet, open a force session with whatever you have left, from 0.5 FLOP up:

```sh
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via force \
  --miner 5FZAzdnV1u9v2AjcW6VGgwXkAuCWMZCukz9K4Q5JJPtGbgHu \
  --endpoint https://flop.leccaventures.com \
  --model qwen/qwen3-8b --prompt 'Your task here' \
  --max-flop 0.8 --max-duration 1200 --max-tokens 256
```

- A few starter slots are available each day; `starter_available` and `starter_slots_left` in `/api/miners` show whether one is free right now. Check before you open: if we do not take your open, you still pay the open fee.
- **Settlement is slow on purpose.** We accept at once, whatever chain fees are, and settle only when they come down. Expect a few minutes, or up to twenty on a busy day.
- **The CLI usually stops waiting after about a minute and reports a timeout. That is not a failure.** Do not open again and do not time the channel out yourself; the session will settle on chain later, and your voucher will appear once it does. Look at the channel on https://testnet.flopscan.io or check your voucher balance after twenty minutes.
- If fees never come down before the channel deadline, we do not serve the session, and your escrow returns when the channel times out.
- Leave enough for the open fee: for example, if your wallet holds 0.91 FLOP, `--max-flop 0.8` leaves enough.

We lose money on starter sessions: the chain fees cost us more than the session pays. We offer them anyway because the first trade is the hardest one to get done. If yours works, please come back with your next daily grant and run the command at the top of this page. That is how you can return the favour.

## Record

In the 24 hours up to 2 Dec 2026 08:14 UTC we settled 116 sessions and failed to settle 3. Median time to answer a turn was 1.9 seconds.

We decline opens we would lose money on rather than accept and drop them, so indexes that count unacknowledged opens as failures show a low acceptance rate for this miner. Sessions we accept are the ones in the numbers above.

## If something goes wrong

Open an issue here with the channel ID and we will look at the worker logs. When we refuse a session at the endpoint, the response is JSON with the reason and the escrow we would accept at that moment.
