<div align="center">

# CATCH

### A buyer waiting where dreamDEX liquidations land. Resting liquidity at the prices positions will be force-closed, re-checked by the chain in the same block.

[![Status](https://img.shields.io/badge/status-live%20on%20Hideki-16a34a)](#live-status)
[![Network](https://img.shields.io/badge/network-Somnia%20Hideki%20testnet%2050383-4DA2FF)](#live-status)
[![Contract tests](https://img.shields.io/badge/forge%20tests-92%20%2B%2011%20invariants-16a34a)](#invariants)
[![Fuzzing](https://img.shields.io/badge/fuzz-2%2C000%20runs%2C%20200k%20stateful%20calls-16a34a)](#invariants)
[![Engine tests](https://img.shields.io/badge/engine%20tests-21%20passing-16a34a)](#the-engine)
![Stack](https://img.shields.io/badge/Solidity%20%2B%20Somnia%20Reactivity%20%2B%20markets--sdk-1f1f23)

[![Live](https://img.shields.io/badge/Live-catch--backstop.vercel.app-e2a336?labelColor=141415)](https://catch-backstop.vercel.app) [![Check your position](https://img.shields.io/badge/Check-your%20liquidation-141415?labelColor=141415)](https://catch-backstop.vercel.app/app/#/check) [![Run it](https://img.shields.io/badge/Run%20it-three%20commands-141415?labelColor=141415)](#run-it) [![Mechanism](https://img.shields.io/badge/Mechanism-step%20by%20step-141415?labelColor=141415)](#the-catch-loop-step-by-step) [![Evidence](https://img.shields.io/badge/Evidence-what%20is%20proven-141415?labelColor=141415)](#whats-real-vs-pending)

</div>

On dreamDEX, a liquidation does not go to a private liquidator first. The engine cancels the account's resting orders and then closes the position **into the public order book**, limit-priced at most its maximum liquidation spread from the mark. Only if that fails does it reach a backstop bidder, then the insurance fund, then auto-deleveraging of profitable traders. The book is the first line of defence, and on a young venue it is often empty. Catch is a vault that stands in the book at the prices where liquidations will land, and drops each order the moment the positions behind it change.

```
every open position's liquidation price   →   a post-only order inside the engine's close window   →   the liquidation has a buyer
```

No admin can move depositor funds, no order rests where a liquidation cannot reach it, and no exposure is taken beyond caps fixed at deploy.

**Who it's for.**

- **Every dreamDEX trader.** Paste your address into [Check my position](https://catch-backstop.vercel.app/app/#/check) and see, for each open perp, where it gets liquidated and whether anyone is waiting in the book to take it when it does. If nobody is, your close falls past the book toward a backstop bidder, the insurance fund and auto-deleveraging. It takes ten seconds, needs no wallet and no signature, and the answer changes every time you open or resize a position.
- **Depositors** who want their USDso to earn from forced flow instead of sitting idle, with every rule enforced by the contract rather than by an operator.
- **The venue**, whose liquidations stop falling through an empty book toward the insurance fund and auto-deleveraging of profitable traders.

## Is anyone waiting under your liquidation?

[![Check my position: a live BTC short with no buyer in its close window](docs/media/check-page.png)](https://catch-backstop.vercel.app/app/#/check)

A perps screen shows your liquidation price. It does not show whether anyone will buy your position when it gets there. Catch already maps every position on the venue, so it answers it for one account on request:

1. **Paste an address** (or press *Use my wallet*). Catch reads each open position, the account's live health and its bankruptcy prices, pinned to one block.
2. **See the close window.** The venue's own single-market solve gives the liquidation price; the engine's maximum liquidation spread (5% today), bounded by the bankruptcy price, gives the window it may close you in.
3. **See who is waiting.** The live book inside that window is walked best price first: how much of your size it would take, at what average price, and how much would fall past it. Catch's own resting orders there are marked, and *waiting for you* when they cite your account.
4. **Share it.** One button posts a card to X tagging @DreamDEXSomnia. The link names only the address; every figure on the card is read from the chain when someone opens it, so it is never stale and never made up.

[![The share card a trader posts](docs/media/check-card.png)](https://catch-backstop.vercel.app/app/#/check)

**What it found the first time we ran it** (block 50,723,592, 2026-11-15 07:13 UTC): the four BTC positions closest to liquidation, 5.8% to 9.4% from the mark and $351K of notional at their liquidation prices, had **$0** resting inside their close windows. The largest, a 3.86 BTC short (`0x74ff…bA72`) liquidating at 69,472, would fall straight past the book. Run it again on any account: `GET /api/check?address=0x…`.

**The loop.** A trader checks, sees an empty window under their position, and shares the card. Everyone who opens the link can check their own. Those empty windows are exactly where Catch quotes, and depositors fund the quotes; the bigger the vault, the more windows it fills, and the next check shows a buyer where there was none. A trader has a reason to come back each time they open or resize a position, and a depositor each time one of those windows is filled. Both loops run on the same number, read live.

## Demo

[![Catch demo: a vault that buys dreamDEX liquidations, on Somnia](https://img.youtube.com/vi/BdENOUNUph8/hqdefault.jpg)](https://youtu.be/BdENOUNUph8)

**[Watch the 4:48 walkthrough on YouTube](https://youtu.be/BdENOUNUph8)**: overview, liquidation map, Somnia Agents prices, the vault and its proofs, a live deposit from a wallet, share cards, Telegram alerts and the deposit lock, all on Hideki testnet.

## Live status

| Surface | Status | Evidence |
|---|---|---|
| **A real trader's liquidation filled a Catch order** | **Proven** | block 36,167,755: a HYPE short held by `0x43a3…476f`, an account outside Catch, fell below maintenance. The liquidation engine, called by another outside address, closed it at tx index 5 into the vault's resting ask at 81.61 (`0x050f62c9…371b`). The Reactivity callback recorded the vault's new −0.15 HYPE position and rested the unwind at index 22 of the same block (`0x13e52e11…5d31`) |
| `CatchVault` v6 on Hideki | **Live** | [`0x8d457dd604a7a386e9766f51bb45f9d5faa4431a`](deployments/hideki.json), tx `0xb1bd0126…5060`, block 47,347,823. 50% market cap, 25% cluster cap, 2% of open interest per market, 1.5% mark-vs-index limit, 120 s index age, 1 hour redeem lock, and the stage-4 takeover quote |
| Stage-4 backstop | **Done on Catch's side; waiting on the dreamDEX owner** | the takeover quote is deployed in v6. On a fork of Hideki, the real LiquidationEngine handed Catch a liquidated BTC long and picked Catch over the live bidder. Adding a bidder is restricted to the engine's owner (the dreamDEX team), so no outside builder can turn it on: `isBidder(v6)` reads `false` until they send the one registration call in [`docs/stage4-backstop.md`](docs/stage4-backstop.md), which simulates successfully from the owner today. Nothing in Catch changes when they do; the dashboard reads `isBidder` live. [More below](#stage-4-the-backstop) |
| Depositors | **Two** | a second wallet (208 USDso) and the operator (18 USDso), $226 in total, each a separate `deposit` with its own lock |
| Orders on the venue's book | **Live** | a keeper on a server quotes the ten busiest markets around the clock; every order and fill is in `deployments/` |
| Same-block auto-cancel | **Proven, 54 times** (36 on v6) | e.g. a test trader closed its HYPE long at tx index 2 of block 35,466,495 (`0x24e2230d…d441`); the validator-issued `onEvent` cancelled the bid it backed at index 16 of the same block (`0x51109d89…bb38`) |
| Fill → position → unwind | **Proven, 23 times** | every fill was recorded by the callback in its own block, with an unwind rested at or beyond entry, e.g. ETH short at 2,415.43 offered back at 2,324.28 (`0x91db9c26…53be`) |
| Contract refusing an order on chain | **Observed** | keeper proposals whose backers moved before the send reverted `OutsideBand(account, lo, hi, price)` |
| Every trade, priced by the venue | **17 fills on v4, every close in profit** | the vault's own MarginBank `PositionUpdated` logs: 8 closes, all positive, +4.66 USDso realized in total; the caught liquidation itself closed for +0.10 (`scripts/live/trades.mjs`, the Trades card on the Vault page) |
| v4's depositor result | **+21.4%** | 45.90 USDso in, 55.72 USDso back on full redemption (`0x14b6ac0a…8597`), computed from the vault's own `Deposited` and `Redeemed` events by `scripts/live/performance.mjs` |
| v5's depositor result | **+8.4%** | 155.76 USDso in; share price 1.0835 at retirement. 126.56 USDso paid back (`0x7e23f2bc…802a`, `0x2402c01e…0755`) and 42.21 USDso still inside v5, in open positions with their unwind orders resting |
| Somnia Agents price check | **Live** | before every order, the keeper reads Somnia Price Feeds, the median that Somnia Agents subcommittees write on chain every 500 ms. It quotes only while that price is under 15 s old, backed by 2+ agents, and the venue mark is within 1.5% of it; refusals are recorded as `AgentPriceCheck`. [More below](#somnia-primitives) |
| Live alerts | **Telegram** | [t.me/catch_liquidation](https://t.me/catch_liquidation): every catch, every fill, and any stage-4 takeover, posted by `scripts/live/alerts.mjs` from the proven record and the engine's `PositionTakenOver` logs |
| Reactivity | **Live, per account** | one `PositionUpdated` subscription per backing account plus the vault itself, reconciled by the keeper every pass |
| Position check | **Live** | [`/app/#/check`](https://catch-backstop.vercel.app/app/#/check) and `GET /api/check?address=0x…`: any account's liquidation prices, close windows, the live book inside them and Catch's orders there, with a share card (`/api/share?kind=check&id=0x…`). Read-only, no signature |
| Dashboard and landing page | **Live** | [catch-backstop.vercel.app](https://catch-backstop.vercel.app), every figure read from Hideki by the engine |

Earlier vaults stay on chain with their records: v1 (`deployments/hideki-v1.json`, venue-wide subscription, too costly), v2 (`hideki-v2.json`, found that the venue's `getOrder` reverts on a deleted order, which made re-checks revert; fixed in the contract with three regression tests), v3 (`hideki-v3.json`, caps too small for the deposit), v4 (`hideki-v4.json`, the vault that made the catch; replaced by v5 to add the open-interest cap, the price check and the redeem lock, with no open position at retirement), v5 (`hideki-v5.json`, +8.4%; replaced by v6 to add the stage-4 takeover quote and a fix the stateful fuzzer found: an unwind could take a seventh order slot on a market already holding six).

```mermaid
flowchart TD
    A["every open position<br/>getSideHoldersPaginated + getAccountHealth + getBankruptcyPrice"] --> B["liquidation map<br/>catch windows, clusters by price"]
    B --> C["anyone calls CatchVault.place<br/>the vault re-derives every number and rests a post-only order"]
    D["a backer's position changes<br/>MarginBank PositionUpdated"] -->|Somnia Reactivity, same block| E["CatchVault.onEvent<br/>re-checks every order that account backs"]
    E -->|window no longer holds, or the mark left the index| X["order cancelled"]
    C --> F{"account becomes liquidatable"}
    F --> G["engine closes the position into the book<br/>it fills against Catch"]
    G --> H["vault's own PositionUpdated<br/>unwind order at or beyond entry"]
    F -. without Catch .-> I["empty book · positionsProcessed 0<br/>loss moves down the waterfall"]
```

## Table of contents

- [Demo](#demo)
- [Is anyone waiting under your liquidation?](#is-anyone-waiting-under-your-liquidation)
- [Live status](#live-status)
- [What Catch is not](#what-catch-is-not)
- [The problem](#the-problem)
- [The catch loop, step by step](#the-catch-loop-step-by-step)
- [The catch window](#the-catch-window)
- [Stage 4: the backstop](#stage-4-the-backstop)
- [Somnia primitives](#somnia-primitives)
- [Invariants](#invariants)
- [Attack → test](#attack--test)
- [Risks](#risks)
- [The engine](#the-engine)
- [The dashboard](#the-dashboard)
- [Run it](#run-it)
- [Going live on Hideki](#going-live-on-hideki)
- [Going live on mainnet](#going-live-on-mainnet)
- [What's real vs pending](#whats-real-vs-pending)
- [Feedback to the venue](#feedback-to-the-venue)
- [X posts](#x-posts)
- [Repository layout](#repository-layout)
- [How the numbers were measured](#how-the-numbers-were-measured)

## What Catch is not

Not a liquidation guard: guards help a trader avoid liquidation, Catch is the buyer a liquidation sells into. Not a market maker: it rests nothing near the mark and only stands where the map says forced flow will arrive. Not a keeper: it has no liquidation entry point and never triggers anyone's liquidation. The catch above was sent by someone else; the vault was simply there.

## The problem

From the venue's own LiquidationEngine history on Hideki:

| Window | Account liquidations | Closed into an empty book (`CLOBPartial`, `positionsProcessed 0`) |
|---|---|---|
| 2026-10-20 14:55 → 2026-10-22 07:10 UTC | 363 | **98 (27%)** |
| Last 1,000, read 2026-11-10 | 1,000 | **336 (33.6%)** |

The dashboard recomputes the second row live. On the busiest markets, the resting book inside the windows where the largest clusters would be closed is close to zero; the map page shows it per cluster.

The live LiquidationEngine reports two registered bidders and a 0.5–5% liquidation spread. With the book empty, a liquidation falls toward the insurance fund and ADL sooner than the configuration implies. Of the last 1,000 account liquidations, 114 (11.4%) ended in auto-deleveraging.

## The catch loop, step by step

1. **Read.** For a market, list every holder on each side (`getSideHoldersPaginated`), then read each position, its account health and its bankruptcy price, all pinned to one block.
2. **Map.** Solve each position's liquidation trigger (the venue's single-market solve, with the `10000 ∓ mmBps` factor) and bin liquidation notional by price.
3. **Cluster.** Sweep the catch windows and pick the price inside the most forced size, discounted by distance from the mark so a reachable cluster outranks a distant heap.
4. **Place.** Anyone calls `CatchVault.place(pool, isBid, price, qty, backers)`. The vault re-derives everything on chain: each backer's position, side and catch window, the mark against the oracle index, the market and cluster caps, and the open-interest cap. It rests a post-only order or reverts with the numbers that failed.
5. **React.** A Somnia Reactivity subscription on MarginBank `PositionUpdated` calls `CatchVault.onEvent` in the same block. Every order the changed account backs is re-checked and cancelled if its window no longer contains the price or the mark has left the index.
6. **Catch.** When the engine closes a liquidated position into the book, it fills against the vault's order.
7. **Unwind.** The vault's own `PositionUpdated` rests an unwind order at or beyond entry. Anyone may re-price it further from the mark; nobody may price it past entry.

## The catch window

The engine closes a liquidated position into the book no further than its maximum liquidation spread from the mark at trigger. An order can only catch a position if it sits in:

| Side | Window | Bound |
|---|---|---|
| Long (vault bids) | `[liq × (1 − maxSpread), liq]` | floored at the venue's bankruptcy price when it lies inside |
| Short (vault asks) | `[liq, liq × (1 + maxSpread)]` | capped at the bankruptcy price when the venue reports one above `liq` |

The short-side rule exists because the live venue reports a short's bankruptcy price at its entry, below the liquidation price. The contract ignores a bankruptcy figure on the wrong side instead of refusing every ask. `CatchVault.catchWindow(account, pool)` exposes the window; `engine/src/math.mjs` computes the same one, and the rehearsal checks they agree.

## Stage 4: the backstop

When the book can't absorb a liquidation, the engine offers the whole position to its registered
bidders, and one of them takes it over at the price it quoted. Catch v6 is a bidder:

- **The interface, recovered from a real takeover.** The engine calls each bidder with
  `0x6627a0db(account, pool, size, markPrice)` and reads `(bool accept, uint256 price)`. Catch
  answers from `fallback`, only when the engine is the caller.
- **The same rules as a book order.** The price is 1% past the mark, inside the engine's own
  0.5–5% band. Catch says no when the mark is off the index or the index is stale, above the
  per-order, per-market or open-interest caps, or without the margin to post. A "no" is
  `(false, 0)`, never a revert, so the engine's waterfall always continues.
- **Proven against the real engine.** `contracts/test/CatchVault.takeover.fork.t.sol` forks Hideki
  one block before a real takeover (BTC, block 45,209,705), registers Catch the way the owner
  registered the live bidder, and replays the original liquidation byte for byte. The engine
  hands Catch the position at 73,159.55. With both bidders registered, it still picks Catch: the
  live bidder took the same position at 73,076.68, a worse price for the liquidated trader.
- **One transaction from live, and it is the venue's to send.** Catch's side is complete. Registration is owner-only (`OwnableUnauthorizedAccount` for
  anyone else). The calldata for v6 simulates successfully from the owner today:
  [`docs/stage4-backstop.md`](docs/stage4-backstop.md). The dashboard reads `isBidder` live.

## Somnia primitives

**Reactivity: the vault's re-check.** Every order is backed by the accounts whose liquidation it
waits for. The vault subscribes to each one's MarginBank `PositionUpdated`. When a backer's
position changes, the validators call `CatchVault.onEvent` in the same block, and the order is
re-derived or cancelled before anyone can trade against a stale quote. 54 cancels and 23 fills
on chain so far ([Live status](#live-status)).

**Somnia Agents: the price Catch trusts.** Somnia Price Feeds is run by Somnia Agents:
subcommittees of validators price each pair across exchanges every 500 ms and write the median
on chain (`0x1998C88D…7D81F` on the Tokyo subchain). Catch relies on it in two places:

- **In the contract, through the venue.** The vault refuses to quote while the venue's mark is
  more than 1.5% from its oracle index, or the index is older than 120 s. Both come from this
  feed: per the venue's SDK, a perp pool's oracle reads `<BASE>/USDC:PERP` for the mark and
  `<BASE>/USDC` for the index, and a call trace of a real Hideki liquidation shows the BTC pool
  reading both.
- **In the keeper, directly and tighter.** Before it snapshots a market, and again right before
  each order, the keeper reads `latestWithQuality("<BASE>/USDC:PERP")`. It quotes only while the
  agents' price is under 15 s old and backed by at least 2 agents, and the venue mark is within
  1.5% of it (`engine/src/pricefeed.mjs`, 6 tests). The freshness and agent count do most of the
  work: the feed's `feedHealth()` reports write stalls of 20–40 s at times, and the keeper stops
  quoting through them. The gap is a backstop, since the venue builds its mark from this same
  feed and blends in other sources on some networks; on Hideki it runs at 0–7 bps. Each refusal
  is kept in the record as `AgentPriceCheck` with both prices, and the Markets page shows the
  agents' price, the gap and the agent count for every market.

## Invariants

| # | Invariant | Enforced in | Tests |
|---|---|---|---|
| 1 | Per-market exposure ≤ `MARKET_CAP_BPS` of assets; one cluster order ≤ `CLUSTER_CAP_BPS` | `_enforceCaps` | `test_invariant1_clusterCap`, `test_invariant1_marketCap`, `test_invariant1_marketCapRevertsWithNumbers`, `testFuzz_placementNeverExceedsCaps` |
| 2 | An order rests only while every backer's catch window contains its price | `_validateCluster`, `_bandHolds`, `onEvent` | `test_invariant2_*` (7), `test_window_*` (6), `test_onEvent_survivorsStayIndexed` |
| 3 | A caught position is never offered back past its entry | `_unwind` | `test_invariant3_unwindBelowEntryReverts`, `test_invariant3_unwindShortAboveEntryReverts`, `test_catch_emitsAndRestsAnUnwindAtOrAboveEntry` |
| 4 | Redemption cancels resting orders to free collateral; no other outflow exists | `redeem`, `_releaseUntilFree` | `test_invariant4_restingOrdersAreCancelledToRedeem`, `testFuzz_roundTripNeverProfits`, `test_noAdminSurface` |
| 5 | The vault never takes liquidity | post-only orders, `CrossesMark` | `test_invariant5_neverCrossesTheMark`, `test_invariant5_postOnlyThatWouldCrossDoesNotRest` |
| 6 | Exposure in a market, counting the vault's own position, stays ≤ `OI_CAP_BPS` of that market's open interest | `_enforceCaps`, `openInterestCap` | `test_invariant6_openInterestCapRevertsWithNumbers`, `test_invariant6_capCountsTheVaultsOwnPosition`, `testFuzz_placementNeverExceedsOpenInterestCap` |
| 7 | No order is placed, and a resting one is released, while the mark is more than `MAX_INDEX_DEVIATION_BPS` from the oracle index or the index is older than `MAX_INDEX_AGE` | `_requireSanePrice`, `priceStatus`, re-check | `test_invariant7_*` (5), `test_priceStatus_reportsEachState` |
| 8 | New shares cannot be redeemed or transferred for `REDEEM_DELAY`; nobody can deposit for, and so re-lock, someone else | `deposit`, `redeem`, `_move` | `test_invariant8_*` (4) |

`cd engine && npm test` → 21 engine tests, including the agents' price check and the close-window walk behind the position check.

`cd contracts && forge test` → 92 tests (75 vault, 13 takeover-quote, 4 on a fork of the live engine) plus a stateful suite of 11 invariants, all passing. The fork tests skip unless `HIDEKI_RPC` is set; see [Stage 4](#stage-4-the-backstop).

Each fuzz test runs 2,000 random inputs. The stateful suite (`test/CatchVault.invariant.t.sol`) runs 2,000 random sequences of 100 calls (200,000 calls) through a handler that does what the real world does to the vault: depositors arrive and leave, shares move, keepers propose good and bad orders, the engine fills them, backers trade or close and Reactivity calls back, the mark drifts, the oracle separates or goes stale, open interest shrinks, time passes. After every call it checks:

| Invariant | Checked after every call |
|---|---|
| Supply | total shares equal what depositors hold |
| No leakage | vault assets equal deposits minus redemptions, to the wei |
| Fairness | no action lowers the value of an existing share |
| Lock | no redemption or transfer of locked shares, no deposit into someone else |
| Caps | every accepted order fit the cluster, market and open-interest caps |
| Windows | every accepted order sat inside each backer's catch window; after any re-check every resting order still does, unless the mark has reached it (the catch) |
| Price check | nothing placed on a stale or dislocated price, nothing left resting on one |
| Entry | an unwind is never priced past entry |
| Maker only | every order was placed on its own side of the mark |
| Bounds | at most six live slots per market, all live |

The first run caught an over-strict check in the suite itself: an order whose price the mark has reached is kept on purpose, because that is when the liquidation fills it. The invariant now states the contract's actual rule.

## Attack → test

| Attack | Answer | Test |
|---|---|---|
| Open a large leveraged position to pull the vault's bid, close it, then trade into the stale order | the close emits `PositionUpdated`; the same-block callback cancels every order that account backs | `test_invariant2_backerUpdateCancelsInTheSameCallback` |
| On a thin market, open a position against yourself and liquidate it into the vault | the vault's total exposure there is held under a slice of that market's open interest, so the trade it can be dragged into is bounded by the market itself | `test_attack_selfLiquidationOnAThinMarketIsBoundedByOpenInterest` |
| Push the mark away from the oracle to fill the vault at a bad price | no placement while the mark is off the index; a resting order is released on its next re-check, in the same callback | `test_attack_markPushedAwayFromIndexReleasesInTheSameCallback`, `test_invariant7_*` |
| Quote against a frozen oracle | a stale or unreadable index refuses placement | `test_invariant7_staleIndexRefusesPlacement`, `test_invariant7_unreadableIndexRefusesPlacement` |
| Deposit just before a visible catch, redeem just after it | shares are locked for the redeem delay, and locked shares cannot be moved to a fresh address | `test_attack_depositAroundAVisibleCatchCannotLeaveAtOnce`, `test_invariant8_lockedSharesCannotBeMovedToAnUnlockedAddress` |
| Deposit dust for another holder to keep resetting their lock | deposits for another receiver revert | `test_invariant8_depositForSomeoneElseReverts` |
| Cite a backer whose window does not contain the price | refused, with the window in the revert data | `test_invariant2_aboveLiquidationPriceReverts`, `test_invariant2_belowBankruptcyReverts` |
| Cite the same backer twice to inflate cluster size | backers must be strictly increasing | `test_place_unsortedOrDuplicateBackersRevert` |
| Cite the vault itself as a backer | refused | `test_place_vaultCannotBackItself` |
| Fill every order slot with dust | a larger cluster evicts the smallest; an equal one is refused | `test_slots_largerClusterEvictsTheSmallest`, `test_slots_fullWithEqualSizeReverts` |
| Call the reactivity handler directly | only the precompile `0x0100` may | `test_onEvent_onlyThePrecompile` |
| Force a fire-sale of a caught position | the unwind price is bounded by entry for every caller | `test_invariant3_*` |
| Inflate shares with a donation | virtual shares and assets in the conversion | `testFuzz_roundTripNeverProfits` |
| Drain through an admin key | there is no owner and no sweep | `test_noAdminSurface` |

## Risks

- **Catching a falling position.** A vault that buys liquidations in a crash can lose money. The caps, the open-interest limit and the entry-bounded unwind limit that loss; they do not remove it.
- **Handler gas.** The callback re-checks only the orders the changed account backs, at most six per market, so each invocation stays bounded.
- **Subscription cost.** The subscription owner holds 32 STT and pays for every callback. Catch subscribes per backing account, not venue-wide; the venue-wide filter on v1 cost about 0.1 STT a minute.
- **Stage 4.** Catch v6 quotes takeovers and won one on a fork of the real engine, but registration is owner-only. Until the venue registers it, Catch covers the book stage on chain and the takeover stage only on the fork.

## The engine

`engine/` is a Node service with no framework:

| File | Role |
|---|---|
| `src/chain.mjs` | network bindings and read ABIs, transcribed from `@somnia-chain/markets-sdk` 0.32.1 |
| `src/reader.mjs` | block-pinned snapshot of one market: holders, positions, health, bankruptcy prices, via Multicall3 |
| `src/math.mjs` | liquidation solve, bins, at-risk notional, catch window, cluster sweep, order sizing |
| `src/service.mjs` | markets, maps, the venue's liquidation history, vault state, events, earlier vaults |
| `src/server.mjs` | `/api/status`, `/api/markets`, `/api/map/:pool`, `/api/liquidations`, `/api/vault`; serves `site/` at `/` and the built dashboard (`dashboard/dist`) at `/app/` |
| `scripts/live/*` | rehearse, fund, deploy, deposit, keeper, liquidator, performance, trades, retire |

`npm test` checks the liquidation solve against the SDK's own `perpLiquidationPrice` and every cluster rule (12 tests).

## The dashboard

`/` is the landing page. `/app/` is the product: a React dashboard (Vite, Tailwind, shadcn/ui, Recharts) with a sidebar, in Catch's own navy, type and colours, light and dark.

| Page | What it shows |
|---|---|
| Check my position | any account's open perps, closest to liquidation first: liquidation price, distance, close window, the live book inside it, how much of the size it would take, Catch's orders there, and a share card |
| Overview | what Catch does in three steps, the last catch, vault assets and share price, orders resting, the empty-book rate, the busiest market's map, how liquidations ended |
| Vault | deposit and redeem through any EIP-1193 wallet with a live preview and your lock time, the share-price line from the keeper's reads, earlier vaults and what their depositors got back, exposure against each cap with the price check per market, resting orders, activity, the contract's rules and the proofs |
| Liquidation map | liquidation notional by trigger price with the resting book in the same bins, cumulative curves, each cluster with its window and the vault order it would produce, what a 1–10% move would force, and the accounts closest to liquidation |
| Markets | every tradeable perp: mark, open interest, funding, positions, at-risk notional, a small map, book coverage, where the vault is quoting |
| Liquidations | the venue's waterfall stage distribution, position liquidations, recent accounts |
| Contracts | every address the app reads, including retired vaults |

**Share cards.** The proven catch, each earlier vault's result and a connected wallet's own
position have a "Post on X" button. It opens a post tagging @DreamDEXSomnia with a link whose
preview is an image card (`/api/share`, drawn by `/api/og`). The link names only which catch,
which vault or which address; every figure on the card is read from the records or the chain
when the card is drawn, so a shared card cannot carry a made-up number.

Results are shown over the period they took ("+21.4% over 12.5 days"), never annualised: a
yearly rate from a short testnet run would be arithmetic, not information.

Red and green only mean longs and shorts being liquidated; amber marks the vault's own catch windows and orders. Every number is read from chain or from the venue's indexer by the engine. A value that has not been read yet is shown as being read, never as zero.

## Run it

```bash
git clone --recurse-submodules https://github.com/subheeksh5599/catch && cd catch
cd contracts && forge test                      # 92 tests + 11 invariants (2,000 runs, 200,000 calls), about a minute
python3 script/hideki-fork-rpc.py 8547 &        # optional: read-only RPC shim for the fork tests
HIDEKI_RPC=http://127.0.0.1:8547 forge test --match-contract TakeoverFork -vv   # the real engine, on a fork
cd ../engine && npm install && npm test          # 21 passed
npm --prefix ../dashboard install && npm --prefix ../dashboard run build   # the dashboard, once
npm start                                        # http://127.0.0.1:8787 (site) and /app/ (dashboard), live Hideki data
```

`NETWORK=shannon npm start` reads Shannon instead. Nothing above needs a key. The first read of a busy market walks every account and can take a few minutes on the testnet RPC.

## Going live on Hideki

The operator key lives in `~/.catch/deployer.key` (mode 0600, outside the repo; override with `CATCH_KEY_FILE`). The scripts load it and never print it.

```bash
cd engine
npm run rehearse                                          # free: constructor and catch windows against the live venue
npm run deploy -- hideki 5000 2500 30 200 150 120 3600    # market cap, cluster cap, unwind spread, OI cap, index deviation (bps); index age, redeem delay (s)
node scripts/live/deposit.mjs hideki 50                   # deposit for yourself; CATCH_KEY_FILE picks the wallet
node scripts/live/keeper.mjs hideki --markets 10          # quote, subscribe per backing account, record evidence and share price
node scripts/live/liquidator.mjs hideki                   # liquidate() any backer the moment the venue allows it
node scripts/live/performance.mjs hideki                  # depositor result from the vault's own events
REDEEM_ALL=1 RETIRE_REASON="…" node scripts/live/retire.mjs hideki v5   # redeem everything, unsubscribe, archive the record
```

Deployment costs about 104M gas. Every transaction lands in `deployments/hideki.json`, which the engine and the dashboard read.

## Going live on mainnet

The bounty's second payment needs Catch placing orders on mainnet within 30 days of the perps
launch. Everything is parameterised for it; the one missing input is the venue's mainnet
MarginBank, which the SDK does not ship yet.

```bash
cd engine
MAINNET_MARGIN_BANK=0x… node scripts/live/mainnet-check.mjs   # read-only readiness check
MAINNET_MARGIN_BANK=0x… node scripts/live/deploy.mjs mainnet 5000 2500 30 200 150 120 3600
MAINNET_MARGIN_BANK=0x… node scripts/live/keeper.mjs mainnet --markets 10
```

`mainnet-check.mjs` checks the RPC and chain id (Tokyo `50321` by default, `MAINNET_CHAIN_ID=5031`
for the Global chain), the MarginBank and its wired system config, the Somnia Price Feeds entry,
and that the operator holds the 32 SOMI a Reactivity subscription needs. Run today, it reports
the Tokyo mainnet RPC and the agents' feed live (BTC from 3 agents, under 2 s old), and the
MarginBank not yet published.

## What's real vs pending

| | State | Evidence |
|---|---|---|
| Liquidations close into the public book first | **Real** | the venue's stage table; live `stageReached` values on the Liquidations page |
| A large share of liquidations found an empty book | **Measured** | the table above, recomputed live |
| Every position and its liquidation price readable from head state | **Real** | the engine maps every market |
| Contract windows match the engine on real accounts | **Rehearsed** | 16/16 identical, `deployments/rehearsal-hideki.txt` |
| Vault rules | **Tested** | 88 Foundry tests against venue doubles that follow the published ABIs, 4 against the deployed engine on a fork, and 11 stateful invariants |
| A contract-owned account resting orders on Hideki | **Real** | v4 and v5 orders; hashes in `deployments/` |
| Same-block cancel from a reactivity callback | **Real** | 54 recorded across v4–v6, e.g. block 35,466,495 |
| Fill handled by the callback, unwind at or beyond entry | **Real** | 23 recorded |
| Position check for any trader | **Real, read-only** | live reads per request; the close-window walk is unit-tested (`engine/test/math.test.mjs`). It reads today's book, which can change before a liquidation arrives |
| Depositors | **Two, small** | a second wallet and the operator, $226 in total. The vault works; it has not been marketed to outside depositors yet |
| A liquidation filled into a Catch order | **Real** | block 36,167,755, a trader outside Catch, liquidated by an address outside Catch |
| Every closed trade's result | **Real** | 8 closes on v4, all in profit, +4.66 USDso realized as booked by MarginBank |
| Depositors got more back than they put in | **Real, twice** | v4: +21.4% on 45.90 USDso; v5: +8.4% on 155.76 USDso. Small size, testnet; not a forecast |
| Stage-4 takeover | **Proven on a fork; registration is the dreamDEX owner's call** | the real engine handed Catch a BTC long and picked it over the live bidder; registration is owner-only, one transaction ([`docs/stage4-backstop.md`](docs/stage4-backstop.md)) |
| Mainnet | **Pending** | dreamDEX perps are testnet-only today; the same scripts deploy to mainnet when the venue launches there |

Foundry cannot fork Hideki directly, because the RPC rejects the EIP-1898 block objects Foundry sends; it does serve archive state by block number. `contracts/script/hideki-fork-rpc.py` translates between the two, which is how the stage-4 fork tests run against the real engine.

## Feedback to the venue

Found while building Catch, in the bounty's format, in [`feedback/`](feedback/):

- [`getBankruptcyPrice` returns the entry price (or less) for every short that is in profit](feedback/bankruptcy-price-shorts-in-profit.md): reproduced on HYPE and BTC with a read-only script, with longs and losing shorts as the control.
- [The stage-4 bidder interface and registration are undocumented](feedback/stage4-bidder-interface-undocumented.md): the callback, the registration arguments and the market-tier list all had to be recovered from traces; a bidder registered for the wrong tier is silently never asked.

## X posts

- [Catch, a vault that buys dreamDEX liquidations](https://x.com/subheeksh/status/2120582581221781825): what it does, the empty-book data and the on-chain results, with the demo video
- [The stage-4 backstop](https://x.com/subheeksh/status/2120582748847153307): the undocumented bidder interface and the fork replay where the engine picked Catch
- [What keeps Catch from quoting into a bad price](https://x.com/subheeksh/status/2120583043710845016): the Somnia Agents price check, the contract's caps, and the risks

## Repository layout

```
contracts/    CatchVault, venue interfaces, tests (Foundry)
engine/       reader, map math, API server, live scripts (Node)
dashboard/    dashboard (React, Vite, shadcn/ui, Recharts), built to /app/
site/         landing page
api/          the same API as serverless functions
deployments/  per-network deployment records, retired vaults, trades, rehearsal output
feedback/     reports to the venue, each with a read-only reproduction
docs/         the stage-4 backstop: interface, fork proof, the registration call
```

## How the numbers were measured

- **27% (98 of 363):** `client.listLiquidations({ limit: 1000 })` on 2026-10-22 returned 1,000 rows from 2026-10-20 14:55 UTC to 2026-10-22 07:10 UTC, 363 of them `AccountLiquidated`; 98 had `stageReached 1` and `positionsProcessed 0`.
- **33.6% (336 of 1,000):** `client.listLiquidations({ kind: "AccountLiquidated", limit: 1000 })` with the same rule, recomputed every 20 s by `engine/src/service.mjs`.
- **+21.4% and +8.4%:** `scripts/live/performance.mjs hideki v4` (and `v5`) sums the vault's `Deposited` and `Redeemed` events from the deposit and redeem transactions in its record, plus what is still inside at the current share price.
- **Trades:** `scripts/live/trades.mjs hideki` reads the receipt of every recorded fill and takes the MarginBank `PositionUpdated` log for the vault: new size, average entry and `realizedPnl` as the venue booked them.
- **The catch:** the liquidation receipt's LiquidationEngine logs name the liquidated account and the sender; the vault's `Caught` event and the callback transaction sit in the same block.
- **Map figures:** `engine/scripts/snapshot.mjs` prints them for any market at the current block.

## judge note

- **`live: keeper record …` commits are automatic.** A job on Catch's server re-read the chain every 30 minutes and pushed what it found in `deployments/`, which the live site serves. The project's own work is in the `feat:`, `fix:`, `test:` and `docs:` commits.
- **After the deadline (Nov 15, 23:59 UTC) those commits changed one line.** Each one rewrote the `readAt` timestamp in `deployments/hideki.trades.json`, and no trade or vault data. You can check this with `git log --since=2026-11-16 --stat`: every record commit touches only that file.
- **Since `9ac3f7d` (Dec 18) a record is committed only when a trade changes.** A fresh read with nothing new no longer makes a commit.
- **The vault record (`deployments/hideki.json`) was last written on 2026-11-14,** before the deadline. Every figure the README quotes comes from that record or from the chain.
