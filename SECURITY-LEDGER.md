# Security reward ledger

Policy: see "Rewards" in [`SECURITY.md`](SECURITY.md). Relay fees are the
`FeeCollected` events of the FeeCollector contract
(`0x7bdD96Bd5125e4B105c2B05BF3a149E9AFc8AAaD` on Avalanche C-Chain).

- Reports received on or before 16 December 2026 (UTC) (R-2026-01 to R-2026-17):
  1,500 VSP per quarter plus 10% of relay fees, from the fourth quarter of
  2026, until they are paid in full.
- Later reports: 500 VSP per quarter plus 25% of relay fees, from the first
  quarter of 2027; accrual limited to 5,000 VSP per calendar year, payouts to
  5,000 VSP or US$1,000 per calendar year; ceiling 5,000 VSP. Each
  settlement pays the reports that became payable in that quarter, from the
  pool balance plus 250 VSP advanced from the next quarter; if that is not
  enough, each reward is reduced in the same proportion and nothing is
  carried forward.

Settled quarterly. Dates are UTC.

## Pool

Amounts in VSP. A quarter's row is completed at its settlement.

| Quarter ending | Fixed | Fees collected | Block range | Fee share | Opening | Paid | Closing |
|---|---|---|---|---|---|---|---|
| 2026-12-31 | 1,500 | at settlement | at settlement | at settlement | 0 | | |

## Queue

Order is by date received. A report whose fix has not shipped is shown by
reference and severity only. R-2026-08 to R-2026-11 were first sent on
11 November 2026 and did not reach us; they were resent on 15 December 2026
and keep their original date.

| # | Received | Ref | Reporter | Summary | Severity | Reward (VSP) | Paid so far | Payment tx |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-11-11 | R-2026-08 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Medium | 300 | | |
| 2 | 2026-11-11 | R-2026-09 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low-Medium | 200 | | |
| 3 | 2026-11-11 | R-2026-10 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 100 | | |
| 4 | 2026-11-11 | R-2026-11 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 100 | | |
| 5 | 2026-11-14 | R-2026-01 | Ibnu ([ibnu76](https://github.com/ibnu76)) | app: an invitation could be paid out twice when revoke or expiry raced a redeem (fixed 2026-12-13) | High | 500 | | |
| 6 | 2026-11-14 | R-2026-02 | Ibnu ([ibnu76](https://github.com/ibnu76)) | app: a negative fee quote zeroed the relay fee (fixed 2026-12-13) | Low | 100 | | |
| 7 | 2026-12-13 | R-2026-03 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Medium | 300 | | |
| 8 | 2026-12-13 | R-2026-04 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 100 | | |
| 9 | 2026-12-13 | R-2026-05 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Medium | 300 | | |
| 10 | 2026-12-13 | R-2026-06 | Zimam Lutfi ([zimamltf](https://github.com/zimamltf)) | not yet disclosed | Medium | 300 | | |
| 11 | 2026-12-13 | R-2026-07 | Zimam Lutfi ([zimamltf](https://github.com/zimamltf)) | not yet disclosed | Medium | 300 | | |
| 12 | 2026-12-15 | R-2026-12 | Rachman | not yet disclosed | Medium | 300 | | |
| 13 | 2026-12-15 | R-2026-13 | Rachman | not yet disclosed | Low-Medium | 200 | | |
| 14 | 2026-12-15 | R-2026-14 | Rachman | not yet disclosed | Low-Medium | 200 | | |
| 15 | 2026-12-15 | R-2026-15 | Rachman | not yet disclosed | Low-Medium | 200 | | |
| 16 | 2026-12-15 | R-2026-16 | Rachman | not yet disclosed | Medium | 300 | | |
| 17 | 2026-12-15 | R-2026-17 | Rachman | not yet disclosed | Low-Medium | 200 | | |

Queue total: 4,000 VSP.

## Reports under the terms of 17 December 2026

Not a queue: each settlement pays the reports that became payable in that
quarter, reduced in the same proportion if its funds do not cover them. The
reward shown is the amount before any reduction. R-2026-19 to R-2026-26 were
received on 16 December 2026 and are settled under these terms at the
reporter's request.

| Received | Ref | Reporter | Summary | Severity | Reward (VSP) | Settled | Paid | Payment tx |
|---|---|---|---|---|---|---|---|---|
| 2026-12-16 | R-2026-19 | Rachman | not yet disclosed | Low | 100 | | | |
| 2026-12-16 | R-2026-20 | Rachman | not yet disclosed | Low | 100 | | | |
| 2026-12-16 | R-2026-21 | Rachman | not yet disclosed | Low | 100 | | | |
| 2026-12-16 | R-2026-22 | Rachman | not yet disclosed | Low | 100 | | | |
| 2026-12-16 | R-2026-23 | Rachman | not yet disclosed | Low | 100 | | | |
| 2026-12-16 | R-2026-24 | Rachman | not yet disclosed | Low-Medium | 200 | | | |
| 2026-12-16 | R-2026-25 | Rachman | not yet disclosed | Low | 100 | | | |
| 2026-12-16 | R-2026-26 | Rachman | not yet disclosed | Low | 100 | | | |
| 2026-12-17 | R-2026-18 | Utkarsh ([hackerrexx](https://github.com/hackerrexx)) | not yet disclosed | High | 500 | | | |
| 2026-12-17 | R-2026-27 | Utkarsh ([hackerrexx](https://github.com/hackerrexx)) | not yet disclosed | Medium | 300 | | | |
| 2026-12-18 | R-2026-28 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Medium | 300 | | | |
| 2026-12-18 | R-2026-29 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low-Medium | 200 | | | |
| 2026-12-18 | R-2026-30 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 100 | | | |
| 2026-12-22 | R-2026-31 | [cezo484](https://github.com/cezo484) | not yet disclosed | Low-Medium | 200 | | | |

Total before any reduction: 2,500 VSP.

## Credited, not rewarded

Valid reports of issues we had already found ourselves, or that an earlier
reporter was first to send.

| Received | Ref | Reporter | Summary | Already recorded |
|---|---|---|---|---|
| 2026-12-15 | C-2026-01 | Rachman | not yet disclosed | internal review, 2026-12-15 |
| 2026-12-15 | C-2026-02 | Rachman | not yet disclosed | internal review, 2026-12-14 |
| 2026-12-16 | C-2026-03 | Rachman | not yet disclosed | internal review, 2026-12-13 |
| 2026-12-16 | C-2026-04 | Rachman | not yet disclosed | internal review, 2026-12-13 |
| 2026-12-16 | C-2026-05 | Rachman | not yet disclosed | R-2026-11 |
| 2026-12-17 | C-2026-06 | Utkarsh ([hackerrexx](https://github.com/hackerrexx)) | not yet disclosed | earlier report, 2026-12-13 |
| 2026-12-19 | C-2026-07 | Emily | not yet disclosed | earlier report, 2026-11-11 |
| 2026-12-20 | C-2026-08 | name to be confirmed | not yet disclosed | R-2026-27 |
| 2026-12-20 | C-2026-09 | lucerion | not yet disclosed | earlier report, 2026-11-11 |
| 2026-12-22 | C-2026-10 | [cezo484](https://github.com/cezo484) | not yet disclosed | earlier report, 2026-12-16 |

## Payments outside the pool

Rewards paid outside this policy are recorded here once sent.

| Date | Reporter | Amount | For | Payment tx |
|---|---|---|---|---|
