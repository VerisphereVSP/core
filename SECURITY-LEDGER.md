# Security reward ledger

Policy: see "Rewards" in [`SECURITY.md`](SECURITY.md). Relay fees are the
`FeeCollected` events of the FeeCollector contract
(`0x7bdD96Bd5125e4B105c2B05BF3a149E9AFc8AAaD` on Avalanche C-Chain).

- Reports received on or before 16 December 2026 (UTC) (R-2026-01 to R-2026-17):
  1,500 VSP per quarter plus 10% of relay fees, from the fourth quarter of
  2026, until they are paid in full.
- Reports received from 17 to 31 December 2026 (UTC): 500 VSP per quarter
  plus 25% of relay fees, from the first quarter of 2027; accrual limited to 5,000 VSP per calendar year, payouts to
  5,000 VSP or US$1,000 per calendar year; ceiling 5,000 VSP. Each
  settlement pays the reports that became payable in that quarter, from the
  pool balance plus 250 VSP advanced from the next quarter; if that is not
  enough, each reward is reduced in the same proportion and nothing is
  carried forward.
- Reports received from 1 January 2027 (UTC): 500 VSP per month plus 25% of
  that month's relay fees (the fee share limited to 500 VSP a month). Each
  month-end settlement pays the reports that became payable in that month:
  every point the same amount, the pool balance divided by the points, and
  never more than 100 VSP per point. What is not paid stays in the pool.

Settled quarterly, and monthly for reports from 1 January 2027. Dates are UTC.

## Pool

Amounts in VSP. A quarter's row is completed at its settlement.

| Quarter ending | Fixed | Fees collected | Block range | Fee share | Opening | Paid | Closing |
|---|---|---|---|---|---|---|---|
| 2026-12-31 | 1,500 | 15.994397 | 96488900 to 104567377 | 1.5994397 | 0 | 1,501.5994 | 0.0000397 |
| 2027-03-31 | 1,500 | at settlement | at settlement | at settlement | 0.0000397 | | |

The settlement of 2026-12-31 was paid on 2027-01-01 in one transaction:
`0xa38c3c92066c3b7496012af380a9bd02e01fe3c66fc5f0ad104fbbe12fda1c54`.

## Queue

Order is by date received. A report whose fix has not shipped is shown by
reference and severity only. R-2026-08 to R-2026-11 were first sent on
11 November 2026 and did not reach us; they were resent on 15 December 2026
and keep their original date.

| # | Received | Ref | Reporter | Summary | Severity | Reward (VSP) | Paid so far | Payment tx |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-11-11 | R-2026-08 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Medium | 300 | 300 | `0xa38c3c92…1c54` |
| 2 | 2026-11-11 | R-2026-09 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low-Medium | 200 | 200 | `0xa38c3c92…1c54` |
| 3 | 2026-11-11 | R-2026-10 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 100 | 100 | `0xa38c3c92…1c54` |
| 4 | 2026-11-11 | R-2026-11 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 100 | 100 | `0xa38c3c92…1c54` |
| 5 | 2026-11-14 | R-2026-01 | Ibnu ([ibnu76](https://github.com/ibnu76)) | app: an invitation could be paid out twice when revoke or expiry raced a redeem (fixed 2026-12-13) | High | 500 | 500 | `0xa38c3c92…1c54` |
| 6 | 2026-11-14 | R-2026-02 | Ibnu ([ibnu76](https://github.com/ibnu76)) | app: a negative fee quote zeroed the relay fee (fixed 2026-12-13) | Low | 100 | 100 | `0xa38c3c92…1c54` |
| 7 | 2026-12-13 | R-2026-03 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Medium | 300 | 201.5994 | `0xa38c3c92…1c54` |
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

Queue total: 4,000 VSP. Paid so far: 1,501.5994 VSP.

## Reports under the terms of 17 December 2026

Not a queue: each settlement pays the reports that became payable in that
quarter, reduced in the same proportion if its funds do not cover them. The
reward shown is the amount before any reduction. These are the reports
received from 17 to 31 December 2026. R-2026-19 to R-2026-26 were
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
| 2026-12-22 | R-2026-32 | Andra | not yet disclosed | Low-Medium | 200 | | | |
| 2026-12-22 | R-2026-33 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-23 | R-2026-34 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-23 | R-2026-35 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-23 | R-2026-36 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-23 | R-2026-37 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-25 | R-2026-38 | [maulanadityaa](https://github.com/maulanadityaa) | not yet disclosed | Medium | 300 | | | |
| 2026-12-25 | R-2026-39 | [maulanadityaa](https://github.com/maulanadityaa) | not yet disclosed | Low | 100 | | | |
| 2026-12-25 | R-2026-40 | [cezo484](https://github.com/cezo484) | not yet disclosed | Low | 100 | | | |
| 2026-12-25 | R-2026-41 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-25 | R-2026-42 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-25 | R-2026-43 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-25 | R-2026-44 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-25 | R-2026-53 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-27 | R-2026-45 | [cezo484](https://github.com/cezo484) | not yet disclosed | Low | 100 | | | |
| 2026-12-29 | R-2026-46 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-29 | R-2026-47 | Andra | not yet disclosed | Low-Medium | 200 | | | |
| 2026-12-29 | R-2026-48 | Andra | not yet disclosed | Low | 100 | | | |
| 2026-12-30 | R-2026-49 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Medium | 300 | | | |
| 2026-12-30 | R-2026-50 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 100 | | | |
| 2026-12-30 | R-2026-51 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 100 | | | |
| 2026-12-31 | R-2026-52 | Vasto | not yet disclosed | Low | 100 | | | |

Total before any reduction: 5,300 VSP.

## Reports under the terms of 1 January 2027

Settled at each month end. A report is listed with its points (Low 1,
Medium 3, High 5); what a point pays is set at the settlement and is never
more than 100 VSP.

| Month ending | Fixed | Fees collected | Block range | Fee share | Opening | Points settled | Paid per point | Paid | Closing |
|---|---|---|---|---|---|---|---|---|---|
| 2027-01-31 | 500 | at settlement | at settlement | at settlement | 0 | | | | |

| Received | Ref | Reporter | Summary | Severity | Points | Settled | Paid | Payment tx |
|---|---|---|---|---|---|---|---|---|
| 2027-01-01 | R-2027-01 | Vasto | not yet disclosed | Low | 1 | | | |
| 2027-01-01 | R-2027-02 | Vasto | not yet disclosed | Low | 1 | | | |
| 2027-01-01 | R-2027-03 | Vasto | not yet disclosed | Low | 1 | | | |
| 2027-01-01 | R-2027-04 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 1 | | | |

## Credited, not rewarded

Valid reports of issues we had already found ourselves, that an earlier
reporter was first to send, or that are not vulnerabilities.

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
| 2026-12-22 | C-2026-11 | Andra | not yet disclosed | earlier report, 2026-12-16 |
| 2026-12-22 | C-2026-12 | Andra | not yet disclosed | earlier report, 2026-12-14 |
| 2026-12-23 | C-2026-13 | Andra | not yet disclosed | not a vulnerability: published policy text |
| 2026-12-25 | C-2026-14 | Andra | not yet disclosed | R-2026-36 |
| 2026-12-25 | C-2026-15 | Andra | not yet disclosed | not a vulnerability: by design |
| 2026-12-25 | C-2026-16 | Andra | not yet disclosed | not a vulnerability: hardening |
| 2026-12-27 | C-2026-17 | Fan Zhu ([z121245017-ai](https://github.com/z121245017-ai)) | not yet disclosed | earlier report, 2026-12-16 |
| 2026-12-27 | C-2026-18 | Fan Zhu ([z121245017-ai](https://github.com/z121245017-ai)) | not yet disclosed | internal review, 2026-12-22 |
| 2026-12-29 | C-2026-19 | Andra | not yet disclosed | internal review, 2026-12-22 |
| 2026-12-29 | C-2026-20 | Andra | not yet disclosed | not a vulnerability: hardening |
| 2026-12-30 | C-2026-21 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | R-2026-47 |
| 2026-12-31 | C-2026-22 | Vasto | not yet disclosed | earlier report, 2026-12-16 |
| 2026-12-31 | C-2026-23 | Vasto | not yet disclosed | internal review, 2026-12-22 |
| 2026-12-31 | C-2026-24 | Vasto | not yet disclosed | earlier report, 2026-12-17 |
| 2026-12-31 | C-2026-25 | Vasto | not yet disclosed | internal review, 2026-12-22 |
| 2027-01-01 | C-2027-01 | Vasto | not yet disclosed | R-2026-53 |
