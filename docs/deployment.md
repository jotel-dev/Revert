# Deployment, Funding & Environment Runbook

**Current Deployment Status:** `NOT VERIFIED` (`RevertEscrow.sol` compiled, ABI exported, fork simulation passing; live Sepolia broadcast held pending owner wallet setup & authorization).

---

## 1. Network & Official Contract Addresses (Ethereum Sepolia `11155111`)

| Contract / Service | Verified Address / URL | Purpose |
|---|---|---|
| **Chain & RPC** | `https://ethereum-sepolia-rpc.publicnode.com` (`chainId: 11155111`) | Ethereum Sepolia RPC |
| **Test USDC** | `0xcc194e1a843B658526D0D5C431f670028582Ae17` (`6` decimals) | Publicly mintable (`mint(address,uint256)`) & claimable via `https://anjoman.ai/dashboard/faucet` |
| **Telegraph V2 Diamond** | `0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b` | Port contract; escrow funded via `approve` + `LedgerFacet.depositUSDC(amount)` |
| **Telegraph Node** | `https://devnode.telegraphprotocol.com` | `ONCHAIN_TX_LOOKUP_GENERAL` (`50000 uUSDC` / `0.05 USDC` quoted) |

> **Important:** A plain ERC-20 `transfer()` of Test USDC to the Telegraph Diamond **does not** credit your escrow account. You must call `IERC20(USDC).approve(DIAMOND, amount)` followed by `LedgerFacet(DIAMOND).depositUSDC(amount)`.

---

## 2. Disposable Wallet Setup & Environment Matrix

Run the local key utility (never prints private keys, checks `.gitignore` first, refuses overwrite by default):

```bash
node scripts/setup-wallets.mjs --generate
node scripts/setup-wallets.mjs --print-public
```

### Environment Variable Classification ([.env.example](../.env.example))

- **Generated Locally (`setup-wallets.mjs`):** `DEPLOYER_PRIVATE_KEY`, `TELEGRAPH_PAYER_PRIVATE_KEY`, `ATTESTOR_PRIVATE_KEY`, `VITE_ATTESTOR_ADDRESS`
- **Mandatory Fixed Network Defaults (pre-populated):** `CHAIN_ID=11155111`, `SEPOLIA_RPC_URL`, `SUPPORTED_USDC_ADDRESS`, `TELEGRAPH_DIAMOND_ADDRESS`, `TELEGRAPH_NODE_URL`, `TELEGRAPH_PAYMENT_RAIL=escrow`, `MAX_PER_REQUEST_UUSDC=100000`, `MAX_TOTAL_BUDGET_UUSDC=2000000`
- **Mandatory Explicit Owner Gate:** `TELEGRAPH_ALLOW_LIVE_SPEND=true` (keep `false` until approved) and `REVERT_ESCROW_ADDRESS` (populated immediately after deploy)
- **Optional / Conditional:** `API_HOST`, `API_PORT`, `CORS_ORIGIN`, `API_AUTH_TOKEN`, `ENABLE_SERVER_BROADCASTER=false`, `BROADCASTER_PRIVATE_KEY`, `VITE_REVERT_ESCROW_ADDRESS`, `VITE_SEPOLIA_RPC_URL`, `ETHERSCAN_API_KEY` (only needed if Etherscan verification is desired)

---

## 3. Funding & Gas Assessment (2026-11-30; Provisional)

- **Current Sepolia RPC fee snapshot:** `eth_gasPrice = 10 wei` and block base fee `8 wei` at the time checked. This unusually low, time-sensitive quote must not be treated as a durable fee cap.
- **Sepolia-fork simulations (local only; no public transactions):**
  - `RevertEscrow` deployment: RPC estimate `16,335,214` gas; local Sepolia-fork receipt `16,205,432` gas. The deployment succeeded with a `16,777,216` gas limit.
  - Payer preparation (`mint` 2 USDC, `approve`, `depositUSDC`): `440,606` gas measured across sequential local-fork calls.
  - A `3,000,000`-gas deployment simulation exhausted its limit.
- **Unresolved discrepancy (`BLOCKER-005`):** `forge test --gas-report` reports `2,347,358` deployment gas with this repository's Cancun profile, far below the Sepolia-fork result. The cause is unknown. The previously documented full-workflow estimate (`<4.5M` gas) is not revalidated against Sepolia's current execution rules.
- **Provisional funding floor only, using a conservative `1 gwei` fee budget:** `DEPLOYER` about `0.021 ETH` for the observed deployment plus the prior `<4.5M` workflow allowance; `TELEGRAPH_PAYER` about `0.0005 ETH` for the measured `0.441M` gas USDC setup. If the deployer also funds the payer, allow about `0.0216 ETH` initially for both wallets plus a standard `21,000`-gas ETH transfer. These are not verified absolute minimums while `BLOCKER-005` remains open.
- **Recommended testnet reserve:** `DEPLOYER` `0.03 Sepolia ETH`; `TELEGRAPH_PAYER` `0.002 Sepolia ETH`; `ATTESTOR` `0 ETH` (off-chain EIP-712 signer only). The payer's ETH may be sent from the deployer. If doing so, fund the deployer with `0.03 ETH`, then transfer `0.002 ETH` to the payer; the transfer itself also consumes deployer gas.
- **Provisional test-USDC quantities:** `DEPLOYER` `10.00 Test USDC` for the planned escrow scenarios; `TELEGRAPH_PAYER` `2.00 Test USDC` deposited in the Telegraph Diamond (`2,000,000 uUSDC`). The unpaid current query quote is `0.05 USDC` maximum authorization; paid cost is not verified.
- **Estimated aggregate gas exposure:** approximately `21.2M` gas if the prior `<4.5M` workflow allowance holds; about `0.000000000212 ETH` at the observed `10 wei`, or `0.0212 ETH` at `1 gwei`. This is a planning estimate, not a verified maximum, until the gas-profile mismatch is resolved.

---

## 4. Sepolia Deployment & Live E2E Execution Commands

1. **Mint & Deposit Test USDC to Telegraph Diamond:**
   ```bash
   cast send 0xcc194e1a843B658526D0D5C431f670028582Ae17 "mint(address,uint256)" <WALLET_ADDR> 10000000 --rpc-url $SEPOLIA_RPC_URL --private-key <KEY>
   cast send 0xcc194e1a843B658526D0D5C431f670028582Ae17 "approve(address,uint256)" 0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b 2000000 --rpc-url $SEPOLIA_RPC_URL --private-key $TELEGRAPH_PAYER_PRIVATE_KEY
   cast send 0x72a70e949362670Bf8bceAd24eFC5b8f950aa08b "depositUSDC(uint256)" 2000000 --rpc-url $SEPOLIA_RPC_URL --private-key $TELEGRAPH_PAYER_PRIVATE_KEY
   curl -s https://devnode.telegraphprotocol.com/v1/ledger/account/<TELEGRAPH_PAYER_ADDR>
   ```
2. **Deploy `RevertEscrow.sol` (requires explicit `BROADCAST=true`):**
   ```bash
   cd packages/contracts
   BROADCAST=true forge script script/DeployRevertEscrow.s.sol:DeployRevertEscrow --rpc-url $SEPOLIA_RPC_URL --broadcast
   ```
3. **Verify First Live Telegraph Purchase & Live App Flow:**
   - Set `REVERT_ESCROW_ADDRESS`, `VITE_REVERT_ESCROW_ADDRESS`, `VITE_ATTESTOR_ADDRESS`, and `TELEGRAPH_ALLOW_LIVE_SPEND=true` in local `.env`.
   - Run `npm run telegraph:live` (`$0.05` max per request, capped at `$2.00` total across restarts/processes via `.revert-spend-ledger.json` + `.lock`).
   - Start `@revert/api` and `@revert/web` and execute live Sepolia Mode A cancel & claim, Mode B condition registration -> Telegraph purchase -> `settleConditional` release, invalid condition rejection (`CONTRADICTED`), and expired deadline `refundExpired`.

---

## 5. Key Rotation & Free/Low-Cost Hosting Configuration

- **Attestor Key Rotation:** `RevertEscrow.sol` stores `escrow.attestor` immutably per escrow. Rotating `ATTESTOR_PRIVATE_KEY` + `VITE_ATTESTOR_ADDRESS` switches all *newly created* escrows cleanly without redeploying contracts; existing active escrows bound to a previous key settle either under the old key before `deadline` or via permissionless `refundExpired()` after `deadline`.
- **Declarative Hosting Templates (Not Yet Deployed):**
  - Backend (`@revert/api`): [render.yaml](../render.yaml) (Render free Node web service, `/health` probe, `sync: false` secrets).
  - Frontend (`@revert/web`): [vercel.json](../apps/web/vercel.json) (Vercel static SPA build + rewrite; configure `VITE_API_BASE_URL` or proxy rewrite to Render API + `VITE_REVERT_ESCROW_ADDRESS` + `VITE_ATTESTOR_ADDRESS`).
