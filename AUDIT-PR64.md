# Security Audit Report — PR #64 "Savanna audit remediation" (main → `12aaa85`)

**VERDICT: SAFE TO MERGE. No chain-halt, fund-loss, or auth-bypass blockers. One residual design-debt item (EVM vote conflation) must be resolved *before* EVM voting is enabled on mainnet, but it is inert today.**

Method: adversarial multi-agent audit of the real objects at `12aaa85` (base `main`) — 10 subsystem finders × 3 independent default-refute verification lenses per finding, a completeness critic + follow-up round, then synthesis. 14 candidate findings, 5 survived verification.

## Executive summary

All 10 claimed remediations were verified against the real objects at `12aaa85` and each fixes its stated issue correctly, including the critical `recalculate_votes()` chain-halt and the missed-block/kick underflows. No new chain-halt path, iterator-invalidation, moved-from read, ABI/table break, or fund-loss regression was introduced. The most consequential residual is that `getevmvote()` still folds EVM weight into the shared `total_votes` field with no separate accounting, so a future `recalculate_votes()` wipe would permanently drop the EVM component until each BP's EVM vote next changes — but EVM voting is not enabled on mainnet and `getevmvote` is now `require_auth(get_self())`-gated, so this is design debt, not a live bug. The deferred-refund/bidrefund removals are fund-safe (rows persist, claims still guarded) but change behavior from auto-delivery to manual claim, which needs a wallet/tooling + release-note follow-up. Test coverage is functional but has real gaps around the exact remediation branches.

## Confirmed findings (most severe first)

### 1. [MEDIUM] EVM vote contributions permanently lost after `recalculate_votes()` zeroes `total_votes`
- **File:** `contracts/eosio.system/src/voting.cpp` (recalc wipe) / `contracts/eosio.system/src/eosio.system.cpp` (getevmvote delta add)
- **What's wrong:** `getevmvote()` folds EVM-derived weight directly into the *same* field used for native stake — `p.total_votes += vote_delta` and `_gstate.total_producer_vote_weight += vote_delta` — with no separate per-producer EVM accounting. `recalculate_votes()` runs every block from `onblock()`; when `_gstate.total_producer_vote_weight <= -0.1` it sets every producer's `total_votes = 0` and rebuilds it by replaying **only** the native voter set via `update_votes(...)`. It never reads the EVM vote store and does not reset it. Because `getevmvote` is delta-based (`current - previous`), a subsequent sync with an unchanged on-chain EVM vote computes a delta of 0 and re-adds nothing.
- **Concrete failure scenario:** EVM voting enabled on mainnet. `getevmvote` adds +5e6 to BP-A's `total_votes`. A recalc later fires; all `total_votes` are zeroed and rebuilt from native voters only, so BP-A's EVM contribution is gone. BP-A's on-chain EVM vote is unchanged, so the next `getevmvote(BP-A)` computes delta 0 and restores nothing — BP-A permanently loses its EVM weight, silently altering the elected producer schedule and (under Savanna) the finalizer set.
- **Why medium not high:** EVM voting is not enabled on mainnet (`getevmvote` asserts `evm_voting_contract != checksum160()`), and the entry point is `require_auth(get_self())`. Knowingly deferred — the code comment says a future redesign should track a per-producer EVM component separately from `total_votes` before EVM voting is enabled. The PR's stated fix (auth + signed-delta underflow) *is* fully applied; this is the acknowledged leftover.
- **Recommended fix:** Before enabling EVM voting on mainnet, track a per-producer EVM component separately and have `recalculate_votes()` re-add each producer's stored EVM component after the native replay, resetting EVM totals consistently on wipe so the delta logic re-syncs. Do not enable EVM voting until this is done.

### 2. [LOW] Restored `regproducer` kick-penalty guard can signed-int64-overflow for governance-set `penalty_hours`
- **File:** `contracts/eosio.system/src/voting.cpp:49`
- **What's wrong:** The guard computes `last_time_kicked.to_time_point() + microseconds( int64_t(kick_penalty_hours) * useconds_per_hour )`. `useconds_per_hour` is 3.6e9 and `kick_penalty_hours` is `uint32_t`; the overflow threshold is `INT64_MAX / 3.6e9 ≈ 2.562e9` hours. Any `kick_penalty_hours` in `[~2.562e9, 4.294e9]` overflows (signed-overflow UB) and yields a nonsensical (possibly past) expiration.
- **Concrete failure scenario:** Governance runs `votebpout(bp, 3000000000)` (`require_auth(_self)`, stored via `kick(BPS_VOTING, penalty)` with no clamp). Later `bp` re-registers: `int64_t(3e9) * 3.6e9 = 1.08e19 > INT64_MAX` → overflow → the penalty gate is bypassed / behaves unpredictably. The normal autokick path uses `pow(2, times_kicked)` (powers of two only: 2^31 safe, 2^32 wraps uint32 to 0), so it never triggers this.
- **Why low:** Not an `onblock` path (no chain halt); requires a trusted `require_auth(_self)` actor to set an absurd (~2.56-billion-hour) penalty; impact confined to that producer's own re-registration.
- **Recommended fix:** Clamp `penalty_hours` in `votebpout`/`kick(BPS_VOTING, ...)` to a sane maximum, or compute the expiration in `uint64_t`/`int128_t` with an explicit bound check.

### 3. [LOW / test-coverage] `delfinkey` freeze-guard: the replacement-allowed branch is untested
- **File:** `tests/eosio.system_finalizer_key_tests.cpp:229`
- **What's wrong:** The guard blocks an active producer's active-key deletion under Savanna *only* when it would drop the keyed set below `last_producer_schedule_size`; otherwise it allows the deletion (normal finalizer-replacement). Tests cover the block path and the unregister-then-delete (guard-bypassed) path, but never the allow-when-enough-replacements path — `active_and_vote_producers()` hardcodes exactly 21 producers, so `other_keyed_active` is always 20 < 21.
- **Concrete failure scenario:** 22+ keyed/active/voted producers under Savanna; producer A deletes its last finalizer key expecting success (21 replacements remain). If the guard regressed to always-block, this legitimate operation would break and no test would catch it.
- **Note:** The production guard itself is correct; this is a coverage gap, not a runtime defect.
- **Recommended fix:** Add a test registering ≥22 keyed active producers, `switchtosvnn`, and assert one active producer can delete its active/last key successfully.

## Remediations verified correct

| # | Claimed fix | File (key site) | Verified correct — why |
|---|---|---|---|
| 1 | recalc halt via negative global vote weight | `voting.cpp` update_votes/voteupdate/recalc | Global floored to ≥0 at every decrement path; recalc replay now passes `recalculating=true`, which skips the stale-proxy/inactive/unregistered `check(false)` aborts that previously halted `onblock`. Two-pronged and sound. |
| 2 | EVM-vote auth + unsigned-subtraction underflow | `eosio.system.cpp` getevmvote | `require_auth(get_self())` added; delta rewritten as signed `(current>=previous)? +(current-previous) : -(previous-current)`, eliminating the uint64 wraparound on a vote decrease. (Residual conflation = Finding #1.) |
| 3 | Missed-block kick counter underflow | `system_kick.cpp` check_missed_blocks | `missed_blocks_per_cycle` decrement clamped: `(x > correction) ? x - correction : 0`; types confirmed. No uint32 underflow. |
| 4 | onblock `get_balance` abort on missing TEDP balance | `producer_pay.cpp` get_balance_or_zero | Mirrored token `accounts` row read returns 0 on missing row instead of aborting; no `.get()` on a possibly-absent row remains reachable from `onblock`. Downstream already handles amount≤0. |
| 5 | Savanna finalizer key-deletion schedule freeze | `finalizer_key.cpp` delfinkey | Conditional guard blocks active-producer active-key deletion under Savanna only when it would drop the keyed set below schedule size; allows normal replacement otherwise. Logic correct (coverage gap = Finding #3). |
| 6 | lifetime_missed_blocks double count | `system_rotation.cpp` / `kick()` | Redundant `lifetime_missed_blocks +=` removed from rotation; `kick()` already accumulates it once. Single accounting confirmed. |
| 7 | membership-based schedule-metrics rebuild | `voting.cpp` schedule_metrics_changed | Rebuild keyed on producer-set membership (`producer_name`), not stale positional state; post-`std::move` reads touch only trivially-copyable `producer_name` (memory-safe). |
| 8 | removal of deferred refund/bidrefund txs | `delegate_bandwidth.cpp`, `name_bidding.cpp` | Deferred sends + `cancel_deferred` removed (disabled under Spring/Savanna). Refund rows written to state *before* the removed send; `refund`/`bidrefund` still enforce delay + erase-on-payout. Fund-safe (UX regression = Residual). |
| 9 | stale BP rotation duplicate schedules | `system_rotation.cpp` check_rotation_state | `clear_rotation` unified; rotation cleared whenever `total_active_voted_prods <= TOP_PRODUCERS`; no duplicate/stale proposed schedules. |
| 10 | regproducer kick-penalty guard | `voting.cpp:48-53` | Guard restored and functional (blocks re-register before penalty expiry). Overflow edge for absurd governance input = Finding #2 (low). |

## Residual risks / recommendations

- **EVM partial-sync design debt (Finding #1) — BLOCKER for EVM enablement.** Do not enable EVM voting on mainnet until per-producer EVM weight is tracked separately from `total_votes` and reconciled inside `recalculate_votes()`. Acknowledged in-code.
- **Deferred-refund UX regression (info).** `undelegatebw`/`changebw` no longer auto-deliver the 3-day refund, and `bidname` no longer auto-refunds an outbid bidder. Funds are never lost or locked — the `refund_request`/`bid_refund` rows persist and remain claimable after the delay via the still-guarded `refund` / `bidrefund` actions (delay check preserved, row erased on payout, only rightful recipient paid). **Action:** update wallets/tooling to surface and submit `refund`/`bidrefund`, and add a prominent release note.
- **Kick-penalty overflow (Finding #2).** Add an upper clamp on `votebpout`/`kick(BPS_VOTING,...)` penalty hours.
- **Fragile-but-currently-correct:** `finalizer_auth_info` default ctor leaves `key_id` uninitialized (only ever set by the explicit ctor or deserializer before any read — safe today; add an in-class `{}` initializer for robustness). The `fin_key_id_generator` field named `next_finalizer_key_id` actually stores the *last-assigned* id (ids remain monotonic/unique/non-reused, id 0 valid — rename/fix comment). Normalized EVM vote truncation via `.lo.lo` is pre-existing, unreachable at current supply, non-halting — revisit with the EVM redesign.

## Test coverage assessment

Functional coverage exists for guard *outcomes*, but several remediation branches are not directly exercised — a regression reverting them could pass green:

- **Recalc-halt (fix #1, most critical):** No test references `recalculate_votes`/`recalculating` or drives `total_producer_vote_weight` below −0.1 with a stale voter row through `onblock`. Add a test seeding a negative global + stale voter rows, produce a block, assert no halt and correct drain.
- **EVM underflow arithmetic (fix #2b):** Only the auth gate + "contract not set" guard are tested. `setvotecontr` is never called and no vote-decrease delta is exercised. Add a decrease-delta test once EVM design is finalized.
- **Kick-counter clamp (fix #3):** Autokick test asserts end-state only; no test forces `correction > missed_blocks_per_cycle`. Add a targeted clamp test.
- **delfinkey allow-branch (fix #5):** Untested (Finding #3).
- **Well-covered:** delfinkey block path + unregister-then-delete; EVM auth gate; autokick end-to-end lifetime/threshold; deferred-refund removal exercised indirectly via existing refund tests.

Overall the shipped contract code is correct; the primary gap is regression-protection for the exact fix branches, not live correctness.
