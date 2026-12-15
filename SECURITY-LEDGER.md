# Security reward ledger

Policy: see "Rewards" in [`SECURITY.md`](SECURITY.md). Each quarter the pool
accrues 1,500 VSP plus 10% of relay fees collected by the FeeCollector
contract (`0x7bdD96Bd5125e4B105c2B05BF3a149E9AFc8AAaD` on Avalanche C-Chain,
`FeeCollected` events), from the fourth quarter of 2026; limited to
20,000 VSP per calendar year; ceiling 12,000 VSP; settled quarterly.

## Pool

Amounts in VSP. A quarter's row is completed at its settlement.

| Quarter ending | Fixed | Fees collected | Block range | Fee share (10%) | Opening | Paid | Closing |
|---|---|---|---|---|---|---|---|
| 2026-12-31 | 1,500 | at settlement | at settlement | at settlement | 0 | | |

## Queue

Order is by date received. A report whose fix has not shipped is shown by
reference and severity only.

| # | Received | Ref | Reporter | Summary | Severity | Reward (VSP) | Paid so far | Payment tx |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-11-14 | R-2026-01 | Ibnu ([ibnu76](https://github.com/ibnu76)) | app: an invitation could be paid out twice when revoke or expiry raced a redeem (fixed 2026-12-13) | High | 500 | | |
| 2 | 2026-11-14 | R-2026-02 | Ibnu ([ibnu76](https://github.com/ibnu76)) | app: a negative fee quote zeroed the relay fee (fixed 2026-12-13) | Low | 100 | | |
| 3 | 2026-12-13 | R-2026-03 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Medium | 300 | | |
| 4 | 2026-12-13 | R-2026-04 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Low | 100 | | |
| 5 | 2026-12-13 | R-2026-05 | Ibnu ([ibnu76](https://github.com/ibnu76)) | not yet disclosed | Medium | 300 | | |
| 6 | 2026-12-13 | R-2026-06 | Zimam Lutfi ([zimamltf](https://github.com/zimamltf)) | not yet disclosed | Medium | 300 | | |
| 7 | 2026-12-13 | R-2026-07 | Zimam Lutfi ([zimamltf](https://github.com/zimamltf)) | not yet disclosed | Medium | 300 | | |

Queue total: 1,900 VSP.

## Payments outside the pool

Rewards paid outside this policy are recorded here once sent.

| Date | Reporter | Amount | For | Payment tx |
|---|---|---|---|---|
