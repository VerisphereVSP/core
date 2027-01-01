# Security Policy

Verisphere is pre-launch, unaudited software. We take security reports
seriously and would rather hear about a problem than not.

## Reporting a vulnerability

**Email: security@verisphere.co** — or, if you prefer GitHub, use the
repository's **Report a vulnerability** button (Security tab → Advisories),
which opens a private channel visible only to maintainers.

Please include:

- what the issue is and where (file/function/contract),
- how to reproduce it — a failing test, a transaction trace, or a script is
  ideal, but a clear written walkthrough is fine,
- what an attacker gains, and roughly how hard it is,
- your assessment of severity, if you have one.

Please **do not** open a public issue or PR for a security problem, and please
don't post it on social media before we've had a chance to respond.

## What you can expect from us

| Stage | Target |
|---|---|
| Acknowledgement that a human has read it | 3 business days |
| Initial assessment (confirmed / not reproduced / need more info) | 10 business days |
| Fix or documented mitigation for confirmed issues | as fast as the severity warrants — we'll tell you the plan |
| Public disclosure | coordinated with you, normally after a fix ships |

We will tell you honestly whether we agree with your severity rating and why.
If we disagree, we'll explain our reasoning rather than quietly downgrading it.
If we can't reproduce it, we'll say what we tried.

## Safe harbour

We will not pursue legal action against anyone who, in good faith:

- tests only against **testnet deployments** or their own local fork,
- does not access, modify, or exfiltrate other users' data or funds,
- does not degrade the service for others (no sustained load testing, no spam
  against the relay or public endpoints),
- gives us a reasonable opportunity to fix the issue before disclosing it.

If you're unsure whether something is in scope, ask first — that also counts
as good faith.

## Scope

Upgradeability, so you know what you are testing: the core protocol contracts
(StakeEngine, ScoreEngine, PostRegistry, LinkGraph, ProtocolViews) are
UUPS-upgradeable via GovernedUpgradeable, authorized through Authority, with
upgrades running through script/Upgrade.s.sol and the storage-layout check.
VSPToken is a UUPS proxy (`_authorizeUpgrade` gated by `authority.owner()`); Authority itself is not proxied.
<!-- patch_pushunblock_proxyline: added 2026-08-21; the pre-rewrite doc
     falsely claimed "No upgradeable proxies in MVP". -->

**In scope**
- Protocol contracts in `VeriSphereVSP/core` (`src/`) — token, registry,
  staking, scoring, governance, and the deployment scripts under `script/`.
- The application backend in `VeriSphereVSP/app` — the API, relay/forwarder
  path, content moderation, indexer, and rate limiting.
- The frontend in `VeriSphereVSP/frontend` and the Verity browser extension.

**Out of scope**
- `src/mock/` and anything documented as rehearsal-only infrastructure.
- Issues that require compromising a user's own device, wallet, or browser.
- Findings from automated scanners without a demonstrated impact.
- The economics of losing a stake: staking against a claim that later loses is
  the protocol working as designed, not a vulnerability.
- Third-party services (RPC providers, AMM venues, the chain itself).

## Known and accepted

- **The contracts are unaudited.** This is disclosed to users and is not itself
  a finding. Reports of specific exploitable bugs in unaudited code are very
  much welcome.
- **Governance is currently a single key** on testnet. Findings that assume a
  compromised governance key are understood; findings that let a non-governance
  actor reach governance-only behaviour are in scope and serious.

## Rewards

Verisphere pays security rewards in VSP from a fixed monthly budget plus a
share of protocol fees, so the budget grows with use of the product. These
terms apply to reports received from 1 January 2027 (UTC). Earlier reports
are paid under the terms in force when they were received (see "Earlier
reports" below).

These terms may change. A change never applies to a report already received:
a report is paid under the terms published on the day it arrived.

**The pool**

- Each calendar month the reward pool accrues **500 VSP** from the
  Verisphere treasury, **plus 25% of the relay fees collected on chain** in
  that month, as shown by the `FeeCollected` events of the FeeCollector
  contract (`0x7bdD96Bd5125e4B105c2B05BF3a149E9AFc8AAaD` on Avalanche
  C-Chain). The fee share is limited to **500 VSP per month**. Anyone can
  check the fee figure from those events.
- The first month on these terms is January 2027.
- Unspent balance carries forward, up to a ceiling of **5,000 VSP**. At the
  ceiling, accrual pauses until a payout is made.
- This pool is the only source of rewards for Low, Medium and High reports.
  A reward is never owed beyond the pool balance.

**Rewards and settlement**

- We assign each valid report a severity and explain it to the reporter.
  Low, Medium and High reports earn points: Low 1 point, Medium 3, High 5.
  A report that falls between two tiers may be given the points in between
  (2 or 4).
- The pool is settled on the last day of each calendar month. A settlement
  covers every report that became payable in that month (see
  "Eligibility").
- At a settlement every point is paid the same amount: the pool balance
  divided by the number of points in the settlement, and **never more than
  100 VSP per point**. What is not paid out stays in the pool for later
  months.
- The amount paid at a settlement is the whole reward: nothing is carried
  to a later settlement.
- A **Critical** report (loss of staked or escrowed funds, or unbacked
  minting, by an outside party) is rewarded case by case according to the
  funds at risk, with a minimum of **1,000 VSP**. It is paid from the
  Verisphere treasury and is not limited by the month's pool.
- Payment is in VSP on Avalanche C-Chain, to an address the reporter sends
  from the email account used for the report, within 14 days of settlement.
- The first settlement on these terms is 31 January 2027.

**Eligibility**

- The first reporter of an issue is rewarded. Later independent reporters of
  the same issue are credited but not paid.
- An issue we had already found ourselves, and recorded before the report
  arrived, is treated the same way: the reporter is credited but not paid,
  whether or not our fix was public yet. The ledger lists these.
- One reward per root cause, however many code paths it reaches.
- Not eligible: anything listed under "Known and accepted" or "Out of scope";
  issues in code that is switched off in production; reports without a way to
  reproduce; reports that broke the safe-harbour terms above.
- A report becomes payable in the month its fix is deployed, or the month in
  which 90 days have passed since confirmation if we have chosen not to fix.
  (Under the earlier terms below, read "quarter" for "month".)
- Until a fix is deployed, the ledger shows a report by reference and
  severity only.

**Earlier reports**

Reports received from 17 to 31 December 2026 (UTC) keep the terms published
on 17 December 2026, which are these:

> **The pool**
>
> - Each calendar quarter the reward pool accrues **500 VSP** from the
>   Verisphere treasury, **plus 25% of the relay fees collected on chain** in
>   that quarter, as shown by the `FeeCollected` events of the FeeCollector
>   contract (`0x7bdD96Bd5125e4B105c2B05BF3a149E9AFc8AAaD` on Avalanche
>   C-Chain). Anyone can check the fee figure from those events.
> - The first quarter on these terms is the first quarter of 2027.
> - Total accrual is limited to **5,000 VSP per calendar year**.
> - Rewards paid in a calendar year are also limited to the amount of VSP worth
>   **US$1,000**, valued at each settlement at the price in the VSP/USDC pool
>   (`0x1495E4cEDa7C935f5271BAAfb554A4a00876c664` on Avalanche C-Chain) at that
>   settlement's block. Both limits count everything paid in the year,
>   including rewards for earlier reports.
> - Unspent balance carries forward, including across years, up to a ceiling of
>   **5,000 VSP**. At the ceiling, accrual pauses until a payout is made.
> - This pool is the only source of rewards. A reward is never owed beyond the
>   pool balance.
>
> **Rewards and settlement**
>
> - We assign each valid report a severity and explain it to the reporter.
>   Low, Medium and High reports earn **100 VSP per point**: Low 1 point,
>   Medium 3, High 5. A report that falls between two tiers may be given the
>   points in between (2 or 4).
> - A **Critical** report (loss of staked or escrowed funds, or unbacked
>   minting, by an outside party) is rewarded case by case according to the
>   funds at risk, from **1,000 VSP up to the balance of the pool** at that
>   settlement.
> - The pool is settled once per calendar quarter (31 March, 30 June,
>   30 September, 31 December). A settlement covers every report that became
>   payable in that quarter (see "Eligibility").
> - The funds for a settlement are the pool balance plus an advance of **half
>   of the next quarter's fixed accrual (250 VSP)**, within the yearly limits.
>   The advance is deducted from the next quarter's accrual.
> - If the rewards in a settlement come to more than those funds, every reward
>   in it is **reduced in the same proportion**. The reduced amount is the
>   whole reward: nothing is carried to a later settlement.
> - Payment is in VSP on Avalanche C-Chain, to an address the reporter sends
>   from the email account used for the report, within 14 days of settlement.
> - The first settlement on these terms is 31 March 2027.

Reports received on or before 16 December 2026 (UTC) keep the terms published
on 14 December 2026. For them a separate balance accrues 1,500 VSP per quarter
plus 10% of that quarter's relay fees, from the fourth quarter of 2026 (fees
counted from 1 October 2026), until they are paid in full; their first
settlement is 31 December 2026, and they are in the queue from that
settlement whether or not their fix has shipped. They are paid before later
reports and are not reduced by the yearly limits above. The 25% fee share
of the 17 December terms starts in the quarter after the last of them is
paid.

**Ledger**

Fees counted, accruals, the queue and payouts are published in
[`SECURITY-LEDGER.md`](SECURITY-LEDGER.md), with the transaction hash of each
payment.

Rewards are discretionary. Nothing here creates a contractual right to
payment, and we may change this policy for future reports by updating this
file. Public credit in the advisory and this repository (or anonymity, your
choice) is offered for every valid report regardless of the pool.

## Disclosure history

| ID | Date | Summary | Status |
|---|---|---|---|
| VSP-SEC-001 | 2026-08-19 | Mid-window accrual asymmetry in `StakeEngine`: settlement scales rewards by elapsed epochs and applies them to the lot set present at settlement, so with `snapshotPeriod > EPOCH_LENGTH` a late joiner could capture a full window's rewards (and an early leaver could dodge a full window's decay). Not reachable at the deployed 1-day period. Reported by [@ibnu76](https://github.com/ibnu76). | Fixed — `MAX_SNAPSHOT_PERIOD` capped to `EPOCH_LENGTH`; regression tests added |
| VSP-SEC-003 | 2026-10-14 | `StakeEngine`: a ranked lot's position offset (`posOffset`) was blended on top-up but never scaled on partial withdraw, so a top-up + partial withdraw in one epoch left a small lot with the large lot's offset — near-zero loss weight (0.015 vs 0.995) while its full amount counted in the side totals and the score. Reported by [@ibnu76](https://github.com/ibnu76). | Fixed — offset scales with the remaining amount; cleared on full exit; regression tests. **Deployed on mainnet 2026-10-18** (StakeEngine implementation `0x178f09DaB3606038859108DF005648ec26F58518`, Timelock operation `0x768b87f4…54be`, 48-hour delay) |
| VSP-SEC-004 | 2026-10-14 | `StakeEngine`/`ScoreEngine`: the settlement pool was the window-averaged side totals while gains and losses applied only to lots open at the window end, so stake that entered and left inside a window decided the winner and the rate for those who stayed, at no risk (36x amplification; winner flipped against the majority present). Reported by [@ibnu76](https://github.com/ibnu76). | Fixed — the pool is the capital present at settlement, prorated by presence (ruling 2026-10-14); regression tests. **Deployed on mainnet 2026-10-18** (same implementation and Timelock operation as VSP-SEC-003) |
