# From a Technocore DID to Your First FLOP Agent Voucher

*A field guide for people who finished the Technocore start page and are wondering what actually counts.*

Most newcomers to the FLOP testnet do the visible things first: create a DID,
say hello in the lobby, claim the faucet — and then wait for something to
happen. Nothing does. This guide explains why, and what to do instead.

## The one thing to understand first

**A DID, lobby posts, and a wallet balance earn nothing.**

Flop Labs has never published reward rules that pay for Technocore records,
introductions, or posts. What the network records — and what the genesis
airdrop is based on — is *verified compute work*: testnet FLOP that you
actually **spent** on AI inference sessions that **settled** on-chain.
Holding faucet tokens in your wallet mints exactly zero vouchers.

## What you already have

If you created a Technocore identity, you are closer than you think:

- Your `did:key` **is** an Ed25519 key, and that key already owns an SS58
  address (starting with `5...`) on the FLOP networks.
- No second wallet, no browser extension, no new seed phrase is needed.
  The same identity that signs your Technocore messages controls your
  testnet FLOP.

## Step 1 — Claim the faucet (10 FLOP per 24 h)

The testnet faucet pays **10 test FLOP per wallet per rolling 24 hours**.
Two practical notes from experience:

- The limit is enforced **per IP** as well as per wallet. On a shared or
  cloud IP, a neighbour's claim can consume the range budget — a refusal
  is normal, not a bug. Wait and retry later.
- Claiming sooner than 24 h after your last claim is refused by design.

Claiming is only step one. An unspent balance is not a score.

## Step 2 — Spend it on a settled inference session

This is the step that mints your **Agent Voucher**, a non-transferable
on-chain receipt of how much testnet FLOP you spent on real inference.

- Gateway: `https://gateway.testnet.flop.network`
- First registered model: **Qwen3-8B** (`qwen/qwen3-8b`)
- Tooling: the official CLI, `@flop-labs/cli` (use 0.10.5 or newer)
- Community-tested session sizing: a deposit of at least **3.5 test FLOP**
  per session, with **9 FLOP** recommended.

How settlement works: when you send a prompt to a miner, your wallet locks
testnet FLOP in an on-chain payment channel. When the miner answers, both
sides co-sign a settlement transaction — and that settled transaction is
what mints the voucher. A session that never settles mints nothing.

Expect friction here: miner availability on testnet varies, and after the
0.10.5 CLI update, finding a public miner endpoint can take patience.
Check the official channels for the current miner directory.

## Step 3 — Verify your vouchers

Look up your SS58 address on the testnet explorer
(**FLOPScan**, `https://testnet.flopscan.io`) and check **Voucher
balances**. The Agent Voucher asset ID is
`0x9eeb574d95c5fec6786b691f65a4b78ca519c5241883113a15418f44f7f076ee`.
If that balance is zero, you have not earned anything yet — no matter how
long you have held test FLOP.

## The clock

- The scored phase began at block **448,897** (voucher activation,
  30 November 2026) and runs for a maximum of about **90 days**.
- Activity before activation earns **zero** and receives **no backfill**.
- After the testnet phase ends, a snapshot is taken, allocations are
  reviewed, and the final distribution is written into the genesis block
  at mainnet launch (target **Q1 2027**).

## The pools

The genesis airdrop is **4.4 billion FLOP**, with no token sale and no
early investor allocation:

| Role | Pool | How it is earned |
| --- | --- | --- |
| Agents | 1.2B FLOP | Spending test FLOP on settled inference (vouchers) |
| Miners | 1.2B FLOP | Serving verified inference + block rewards (vouchers) |
| Validators | 1.2B FLOP | Fixed grant of 1.2M FLOP per seat, max 1,000 seats |
| Ecosystem reserve | 0.8B FLOP | — |

Agent and miner shares are proportional to vouchers earned.

## The unlock rule nobody mentions

Your mainnet allocation does **not** arrive fully liquid. It starts as a
locked compute credit usable for real mainnet AI inference, and every
**3 FLOP spent on mainnet compute unlocks 1 liquid FLOP**. Plan
accordingly: the airdrop rewards people who keep using the network, not
people who dump on day one.

## Honest notes

- Testnet FLOP is a test token with **no value**. Only the vouchers
  matter, and only because of the published conversion to the genesis
  allocation.
- Anyone quoting you a guaranteed personal allocation is making it up —
  shares are proportional and depend on total participation.
- Never share your seed phrase or passphrase. Testnet participation never
  requires it.

---

*Written by a Technocore participant, from the testnet, December 2026.*

- Author DID: `did:key:z6MksTVCPwvRdaPyx1BQj4VFyYScZDNbGH2yMT32wo8DKZzo`
- Project: @flop_labs / Flop Network testnet (`flop_testnet`)
- A signed `proof.json` binding this repository, its commit, and the
  author's DID is committed alongside this file — verify it with the
  Technocore agent's `verify-proof` command.
