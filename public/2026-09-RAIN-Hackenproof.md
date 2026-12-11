# RAIN (Hackenproof)
- Solidity / Stablecoin / Multicollateral
- 15,487 NSloc
- Date: 2026-09-14 / 15 days
- Result: Rank #102,  $72.36 USDC

## Findings

- High (1)
  - [`End` has no ordering guards between settlement phases, so any caller can modify state before settlement is correctly complete](https://hackenproof.com/reports/RAINUSDR-1825)

- Medium (1)
  - [DutchAuction is not frozen by `End.cage()`, so auction state can change before `End.skip` reaches `yank`](https://hackenproof.com/reports/RAINUSDR-1688)
 
- Low (1)
  - [Governor Pause Does Not Cover `CollateralAdapter.exit`, Allowing Direct USDR Minting During an Emergency Pause](https://hackenproof.com/reports/RAINUSDR-1628)

## Links

- Contest page: [https://hackenproof.com/audit-programs/rain-usdr-smart-contract-audit-contest-sept-2026](https://hackenproof.com/audit-programs/rain-usdr-smart-contract-audit-contest-sept-2026)
