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

## 3. Funding & Gas Assessment (2026-11-30; Conservative, Residual Open)

- **Current Sepolia fee snapshot (read-only, block `12246366`):** `eth_gasPrice = 10 wei`, base fee `8 wei`, priority fee `2 wei`. These are transient; the assessment below uses an explicit planning cap of `1 gwei` per gas.
- **Compiler/artifact identity:** Solidity `0.8.24+commit.e11b9ed9`; optimizer enabled, `200` runs; `via_ir = false`; compiler target `cancun`; IPFS metadata; no linked libraries; OpenZeppelin Contracts `5.6.1`; Foundry/Anvil `1.10.0`. Creation bytecode is `11,812` bytes (`0x5167eb92ef875e0ee819143459df6a1de4706f9eaea10fa71af8e9af20755788`); runtime bytecode is `10,038` bytes (`0x01751f933e50527a10240f883ca40ef4f3822e72fc0b216920f49a7311c11597`). With the production constructor arguments (owner = deployer; one initial token = Test USDC), initcode is `11,940` bytes, hash `0x49d6c67b4a4ef4fc259b6abbd38003e3dd79468621602932dfcff9d0b11e8d67`. No code changes or linked-library substitutions were made.
- **Execution versus compiler target:** Foundry's default execution `hardfork` is now `amsterdam`, matching the Sepolia schedule, while `evm_version = "cancun"` remains the Solidity compiler target. The Geth Sepolia chain specification schedules Amsterdam at timestamp `1791294816`; the checked Sepolia block timestamp was later. The [EIP-8037 proposal](https://eips.ethereum.org/EIPS/eip-8037) currently remains `Last Call`, so the testnet observation and reference implementation are documented without claiming that the draft is finalized or active on Ethereum mainnet.
- **Why the 6.9x difference occurred:** EIP-8037's current Amsterdam implementation prices new code at `1,530` state-gas units per byte and a new account at `120 × 1,530`. For `10,038` runtime bytes, those two components are `10,038 × 1,530 = 15,358,140` plus `183,600`, totaling `15,541,740` state gas. (This total is derived from the verified artifact size and the proposal's parameters; it is not a trace-level dimension breakdown.) See the [Sepolia chain specification](https://raw.githubusercontent.com/ethereum/go-ethereum/cf1cfbf959b86204f60458ee7fd1406d4317f21f/params/chainspecs/sepolia.json) and [Amsterdam EIP-8037 reference implementation](https://github.com/ethereum/execution-specs/blob/master/packages/testing/src/execution_testing/forks/forks/eips/amsterdam/eip_8037.py).
- **Gas dimensions:** Under EIP-8037, the code-deposit and new-account portions are state gas, separately metered from execution gas; a transaction pays for both. The remaining `663,692` of the `16,205,432` local total includes constructor execution and transaction intrinsic costs, but the available call/receipt traces do not separate those components. No portion is presented as an opcode-level measurement. Public `eth_estimateGas` results are aggregate estimates, not execution-only gas.
- **Controlled deployment measurements (same compiled creation bytecode and one-token constructor arguments unless noted):**

  | Environment | Hardfork / state | Result | Notes |
  |---|---|---:|---|
  | Clean local Anvil | Cancun | `2,347,358` gas | Successful local deployment; legacy execution baseline |
  | Clean local Anvil | Amsterdam | `16,205,432` gas | Successful `debug_traceCall` creation simulation; token address had a minimal non-empty local code fixture to satisfy the constructor's code-length check |
  | Pinned Sepolia fork, block `12246284` | Amsterdam | `16,205,432` gas | Local `eth_estimateGas` and `debug_traceCall`; a separate non-pinned local fork receipt also used `16,205,432` with a `16,777,216` gas limit; no public transaction |
  | PublicNode + Tenderly | Pinned Sepolia block `12246284` | `16,335,214` estimate | Both independent `eth_estimateGas` results; `129,782` above local trace/receipt |
  | Foundry test gas report | Amsterdam | `16,536,386` gas | Three-token test fixture, not the one-token production constructor |

  The public RPC estimate is `442,002` gas below the `16,777,216` simulation limit. A `3,000,000`-gas deployment exhausted its limit. The principal 6.9x discrepancy is explained by the different execution hardfork, but the `129,782`-gas (`~0.80%`) public estimate-versus-local trace difference is not yet explained; **BLOCKER-005 remains open**. A full-size deployment transaction on clean standalone Amsterdam Anvil and a default opcode-level trace on a temporary pinned fork stalled without producing a transaction/trace; both local processes were stopped. PublicNode does not expose `debug_traceCall`, while Tenderly trace access was rate-limited. These limitations do not invalidate the successful call traces and pinned-fork simulation.
- **Payer setup:** Minting `2` Test USDC, approving the Telegraph Diamond, and depositing `2,000,000 uUSDC` used `440,606` gas across local pinned-fork calls. This is simulation evidence, not live settlement evidence.
- **Conservative transaction envelope:** Uses the full `16,777,216` deployment gas limit, one deployer Test USDC mint (`140,274` gas), four token approvals (`4 × 128,599`), two protected escrow creates (`2 × 746,457`), one cancellation (`179,584`), one claim (`181,755`), two conditional escrow creates (`2 × 963,896`), one successful and one rejected settlement attempt (`2 × 418,396`), one timeout refund (`81,534`), and a `21,000`-gas ETH transfer from deployer to payer. This is `22,153,257` deployer gas units. The payer's mint/approve/deposit allowance is `440,606` gas units; total modeled envelope is `22,593,863` gas units.
- **Minimum practical balances under the `1 gwei` cap (still conservative estimates while BLOCKER-005 is open):**
  - If funded separately (no ETH transfer): `DEPLOYER` `0.022132257 ETH`; `TELEGRAPH_PAYER` `0.000440606 ETH`; combined `0.022572863 ETH`.
  - If the deployer funds the payer, the deployer needs `0.022593863 ETH` initially, including the payer's minimum gas balance and the 21,000-gas transfer; the payer receives `0.000440606 ETH`.
  - Maximum modeled aggregate gas expenditure is `22,593,863 × 1,000,000,000 = 22,593,863,000,000,000 wei = 0.022593863 ETH`. The deployment transaction alone is capped at `16,777,216 × 1 gwei = 0.016777216 ETH`. The 1-gwei cap must be enforced when broadcasting; it is not implied by the wallet setup.
- **Recommended low-cost funding:** Fund `DEPLOYER` with `0.03 Sepolia ETH`, then transfer `0.002 ETH` to `TELEGRAPH_PAYER`. This is `0.03 ETH` sourced from one faucet claim, leaves `0.028 ETH` at the deployer and `0.002 ETH` at the payer, and provides headroom over the modeled `0.022153257 ETH` deployer gas envelope plus the payer reserve. After the modeled maximum spend, the remaining reserve is `0.005846743 ETH` at the deployer plus `0.001559394 ETH` at the payer (`0.007406137 ETH` total). If using separate faucet claims, fund deployer with `0.028 ETH` and payer with `0.002 ETH` (`0.03 ETH` total). `ATTESTOR` needs `0 ETH` unless also used as a transaction broadcaster.
- **Test USDC:** Provision `10.00 Test USDC` to `DEPLOYER` for escrow flows and `2.00 Test USDC` to `TELEGRAPH_PAYER`, then deposit the latter into the Telegraph Diamond. Total needed: `12.00 Test USDC`; this is testnet-only. The current unpaid quote for `ONCHAIN_TX_LOOKUP_GENERAL` is `50,000 uUSDC` (`0.05` Test USDC maximum authorization) per request; the configured aggregate cap is `2,000,000 uUSDC` (`2.00` Test USDC). No paid request has been made and actual paid cost is not verified.
- **Free faucet links:** The [Ethereum.org Sepolia faucet directory](https://ethereum.org/en/developers/docs/networks/#sepolia) lists the [Google Cloud Web3 Sepolia faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia), [Chainstack Sepolia faucet](https://faucet.chainstack.com/sepolia-testnet-faucet), and other providers. Alchemy's faucet is also listed there, but currently requires at least `0.001` Mainnet ETH and prior Mainnet activity, so it is not suitable for this no-real-ETH funding plan. The [Anjoman Test USDC faucet](https://anjoman.ai/dashboard/faucet) requires account sign-in and allows one claim per account every 24 hours.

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
   - Run `npm run telegraph:live` (`$0.05` current quote per request, capped at `$2.00` total across restarts/processes via `.revert-spend-ledger.json` + `.lock`).
   - Start `@revert/api` and `@revert/web` and execute live Sepolia Mode A cancel & claim, Mode B condition registration -> Telegraph purchase -> `settleConditional` release, invalid condition rejection (`CONTRADICTED`), and expired deadline `refundExpired`.

---

## 5. Key Rotation & Free/Low-Cost Hosting Configuration

- **Attestor Key Rotation:** `RevertEscrow.sol` stores `escrow.attestor` immutably per escrow. Rotating `ATTESTOR_PRIVATE_KEY` + `VITE_ATTESTOR_ADDRESS` switches all *newly created* escrows cleanly without redeploying contracts; existing active escrows bound to a previous key settle either under the old key before `deadline` or via permissionless `refundExpired()` after `deadline`.
- **Declarative Hosting Templates (Not Yet Deployed):**
  - Backend (`@revert/api`): [render.yaml](../render.yaml) (Render free Node web service, `/health` probe, `sync: false` secrets).
  - Frontend (`@revert/web`): [vercel.json](../apps/web/vercel.json) (Vercel static SPA build + rewrite; configure `VITE_API_BASE_URL` or proxy rewrite to Render API + `VITE_REVERT_ESCROW_ADDRESS` + `VITE_ATTESTOR_ADDRESS`).
