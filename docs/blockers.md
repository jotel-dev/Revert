# Blockers Register

## Active Blockers

### BLOCKER-003 — Sepolia Funding & Broadcast Approval (Required for Live E2E)
- **Severity:** High (blocks live Sepolia deployment and genuine paid Telegraph execution)
- **Category:** Credentials / Funding
- **What is blocked:** Deploying `RevertEscrow.sol` to live Ethereum Sepolia, depositing test USDC into Telegraph Diamond (`0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b`), and executing real paid M2M Telegraph requests (`npm run telegraph:live`).
- **Exact observation (2026-11-30):** The three disposable wallets are generated in local `.env`; all have `0 Sepolia ETH` and `0 Test USDC`, and the Telegraph payer ledger reports `0` available. No public transaction or paid request was sent.
- **Root cause:** Verified — testnet balances and final broadcast/spend approval are still owner-controlled prerequisites.
- **What has completed independently:** Local wallet generation; `.env` is ignored by Git and its Windows ACL is restricted to the owner, SYSTEM, and Administrators; Sepolia chain ID, Test USDC identity, Telegraph Diamond, and an unpaid `402` quote were checked read-only.
- **What is needed from the owner:** Review the provisional funding assessment in [deployment.md](deployment.md), then fund the exact public addresses provided in the milestone report. The payer may receive its Sepolia ETH from the deployer. Do not approve broadcasting or paid requests until the later execution report.
- **Impact on deadline / eligibility:** Mandatory paid M2M Telegraph purchase on Sepolia requires these credentials/funds prior to Dec 1, 2026 submission.

### BLOCKER-005 — Sepolia Deployment Gas Estimate Mismatch
- **Severity:** High (funding estimate and deployment readiness)
- **Category:** Reliability / Testnet
- **What is blocked:** A verified minimum funding amount for the complete live deployment and escrow workflows.
- **Exact observation:** `forge test --gas-report` reports `2,347,358` deployment gas using the repository's Cancun test profile. The Sepolia RPC estimated `16,335,214`; a Sepolia-fork transaction used `16,205,432` gas and succeeded with a `16,777,216` gas limit. A `3,000,000`-gas fork simulation exhausted its limit. All simulations were local; none was broadcast to Sepolia.
- **Root cause:** Unknown. The difference between the local Cancun report and Sepolia-fork execution is verified; a network hardfork or execution-profile difference is suspected but not confirmed.
- **What has been attempted:** Compared Forge gas report, public Sepolia `eth_estimateGas`, and a local Sepolia-fork deployment simulation. The latter reproduced the larger gas use.
- **What can be resolved independently:** Further inspect the current Sepolia hardfork/gas schedule and reproduce the estimate against the exact compiler profile before finalizing funding.
- **What is needed from the owner:** No credentials or funds are required to investigate. Review the provisional one-gwei planning amounts in [deployment.md](deployment.md); do not fund below them until this blocker is resolved.
- **Impact on functionality:** No contract behavior has been tested live. Funding guidance remains provisional, and deployment must wait for an owner-approved execution report.
- **Impact on hackathon eligibility:** Indirect but schedule-critical; it can delay live deployment and evidence capture before the deadline.

### BLOCKER-004 — Hackathon Account-Side Prerequisites
- **Severity:** Medium
- **Category:** Other (Submission Eligibility)
- **What is needed from the owner:** Star `https://github.com/telegraphprotocol/bounties`, confirm Season II registration, and publish `>= 3` original progress updates on separate dates before Dec 1, 2026.

## Resolved Blockers

### BLOCKER-001 — Workspace / Repository Mismatch (`RESOLVED` `2026-11-26`)
- Cloned `https://github.com/jotel-dev/Revert.git` to `C:\Users\PC\Desktop\Revert` and checked out feature branch `feat/protocol-foundation`.

### BLOCKER-002 — Foundry Not Installed (`RESOLVED` `2026-11-26`)
- Installed and SHA256-verified official Foundry `v1.10.0` (`forge`, `cast`, `anvil`) at `%USERPROFILE%\.foundry\bin`.
