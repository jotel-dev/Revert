# Blockers Register

## Active Blockers

### BLOCKER-003 — Sepolia Funding & Broadcast Approval (Required for Live E2E)
- **Severity:** High (blocks live Sepolia deployment and genuine paid Telegraph execution)
- **Category:** Credentials / Funding
- **What is blocked:** Deploying `RevertEscrow.sol` to live Ethereum Sepolia, depositing test USDC into Telegraph Diamond (`0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b`), and executing real paid M2M Telegraph requests (`npm run telegraph:live`).
- **Exact observation (2026-11-30):** The three disposable wallets are generated in local `.env`; all have `0 Sepolia ETH` and `0 Test USDC`, and the Telegraph payer ledger reports `0` available. No public transaction or paid request was sent.
- **Root cause:** Verified — testnet balances and final broadcast/spend approval are still owner-controlled prerequisites.
- **What has completed independently:** Local wallet generation; `.env` is ignored by Git and its Windows ACL is restricted to the owner, SYSTEM, and Administrators; Sepolia chain ID, Test USDC identity, Telegraph Diamond, and an unpaid `402` quote were checked read-only.
- **What is needed from the owner:** Review the conservative funding assessment in [deployment.md](deployment.md), then fund the exact public addresses provided in the milestone report. To minimize faucet claims, the payer may receive its Sepolia ETH from the deployer. Stage 2 and all broadcasts remain paused for owner review.
- **Impact on deadline / eligibility:** Mandatory paid M2M Telegraph purchase on Sepolia requires these credentials/funds prior to Dec 1, 2026 submission.

### BLOCKER-005 — Sepolia Gas Estimate Residual (Partially Resolved)
- **Severity:** Medium (prevents treating the minimum funding estimate as exact)
- **Category:** Reliability / Testnet
- **What is blocked:** Closing the deployment gas discrepancy completely and treating the calculated funding floor as an exact minimum.
- **Verified root cause of the 6.9x discrepancy:** The earlier `2,347,358` gas figure came from Cancun execution. The current Geth Sepolia chain specification schedules Amsterdam at timestamp `1791294816`; the observed Sepolia block timestamp was later. The Amsterdam reference implementation includes EIP-8037 state-creation pricing (`CPSB = 1530`). The contract's `10,038` runtime bytes plus new-account state charges alone account for `15,541,740` state gas. Foundry now defaults to `hardfork = "amsterdam"` while retaining `evm_version = "cancun"` for compilation.
- **Exact remaining observation:** At pinned Sepolia block `12246284`, local Amsterdam-fork `eth_estimateGas` and `debug_traceCall` each returned `16,205,432` gas. A separate local fork deployment receipt (not pinned to an explicit block) also used `16,205,432`. PublicNode and Tenderly each returned `16,335,214` from `eth_estimateGas` for the same initcode and sender, a `129,782` gas (`~0.80%`) difference. The RPC estimate is within the simulated `16,777,216` gas limit, but the reason for the residual estimator-versus-trace difference is not established.
- **Other evidence:** Clean Cancun Anvil deployment: `2,347,358`; clean Amsterdam Anvil `debug_traceCall`: `16,205,432`; the Amsterdam Foundry gas report: `16,536,386` using a three-token test fixture (production script uses one token); a `3,000,000`-gas deployment exhausted its limit. No public transaction was sent.
- **What has been attempted:** Compared artifact/compiler metadata, constructor initcode, clean Cancun and Amsterdam execution, a pinned Sepolia fork, two independent public RPC estimates, Foundry gas reporting, and protocol references. Attempts to mine a full-size transaction on the standalone local Anvil nodes stalled without adding a pending transaction; a default opcode-level trace on a temporary pinned fork also stalled for over 120 seconds. PublicNode does not expose `debug_traceCall`, and Tenderly's trace endpoint was rate-limited. Those local attempts were stopped; no transaction was pending or broadcast. The successful call traces and fork simulation remain available.
- **What can be resolved independently:** The large discrepancy is explained and the deployment profile corrected. The smaller RPC estimate delta remains under investigation; the funding table uses the higher gas-limit envelope and a `1 gwei` fee cap meanwhile.
- **What is needed from the owner:** No credentials, money, or permissions are needed to continue this investigation. Review the conservative assessment in [deployment.md](deployment.md); do not treat the minimum as exact or begin Stage 2 until this residual is closed and the funding report is approved.
- **Impact on functionality:** No contract behavior has been tested live. The contract test suite and local simulations pass; live deployment remains unverified.
- **Impact on hackathon eligibility:** Schedule-critical because public deployment and paid Telegraph evidence remain unavailable pending this blocker and owner approval.

### BLOCKER-004 — Hackathon Account-Side Prerequisites
- **Severity:** Medium
- **Category:** Other (Submission Eligibility)
- **What is needed from the owner:** Star `https://github.com/telegraphprotocol/bounties`, confirm Season II registration, and publish `>= 3` original progress updates on separate dates before Dec 1, 2026.

## Resolved Blockers

### BLOCKER-001 — Workspace / Repository Mismatch (`RESOLVED` `2026-11-26`)
- Cloned `https://github.com/jotel-dev/Revert.git` to `C:\Users\PC\Desktop\Revert` and checked out feature branch `feat/protocol-foundation`.

### BLOCKER-002 — Foundry Not Installed (`RESOLVED` `2026-11-26`)
- Installed and SHA256-verified official Foundry `v1.10.0` (`forge`, `cast`, `anvil`) at `%USERPROFILE%\.foundry\bin`.
