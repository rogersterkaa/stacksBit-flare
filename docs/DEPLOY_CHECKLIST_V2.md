# StacksBit v2: Testnet Deployment Checklist

**Status: Draft. Not yet executed.** Keep this label until every gate below has been verified.

This checklist covers deploying `StacksBitEscrowV2` to **BOT Chain testnet only** (chain ID 968). The mainnet v1 contract (`0x7D4d65AA41dA0e321ad52e46E9120F07D55B5284`) stays untouched.

A passing test suite and a testnet deployment are **not** an independent security audit. No customer funds may be used until the full v2 implementation has had an appropriate security review.

## 1. Gates (all must be true before any deployment)

1. The BOT Chain team has answered the question about replacement contracts.
2. `git branch --show-current` returns `v2-draft`.
3. `git status --short` shows a clean working tree for the contract files, with no unexpected changes.
4. The exact commit hash to deploy is recorded.
5. `npx hardhat test` shows **80 passing**.
6. The deployment configuration targets chain ID **968** only.
7. The deploy script aborts unless the connected chain ID is exactly 968. It must never fall back to mainnet.
8. Static analysis has been run on `StacksBitEscrowV2.sol` (for example Slither) and every finding is either fixed or recorded with a reason.
9. The stablecoin address, decimals and contract code have been verified on the testnet explorer before approval.
10. The deployer and owner wallet addresses are written down and confirmed.

## 2. Secret safety

Check every category, not only `.env`:

```
git ls-files | findstr /i "\.env"
git status --short
git diff --cached
```

- The first command must print nothing.
- `git status --short` must show no `.env` or key files.
- `git diff --cached` must contain no private keys, seed phrases or `0x` strings of 64 hex characters.
- Keys are read from a local `.env` file that is git-ignored.

## 3. Environment

- Deployer wallet holds testnet BOT. Faucet: https://faucet.botchain.ai/zh/basic
- Network: chain ID 968, RPC https://rpc.bohr.life, explorer https://scan.bohr.life
- Never use real funds on testnet, and never approve a test token on mainnet.

## 4. Deploy (testnet only)

5. Run the deploy script. It must print the connected chain ID before sending anything.
6. Save in a private note: the **contract address**, the **deployment transaction hash**, and the **commit hash**.
7. Verify the source code on https://scan.bohr.life.
8. Owner setup: call `setTokenApproved(stablecoin, true)` for the verified testnet stablecoin, then confirm `approvedTokens(stablecoin)` returns true.

## 5. Acceptance tests (two wallets, testnet only)

Record every transaction hash, wallet address, balance and event.

| Test | What must be true |
|---|---|
| Merchant registration | The merchant is registered and the state reads back correctly. |
| BOT invoice | Create, pay from the buyer wallet, confirm delivery. |
| Stablecoin invoice | Create, approve, pay, confirm delivery. |
| Fee accounting | The merchant receives the amount minus exactly 2.5%, including on tips. |
| Fee withdrawal | `withdrawFees` and `withdrawTokenFees` each take only fees. Escrowed balances are unchanged afterwards. |
| Unauthorized withdrawals | Non-owners are refused. |
| Duplicate payment | Paying the same invoice twice is refused. |
| Invalid invoice | Unknown payment IDs are refused. |
| Insufficient amount | Paying below the price is refused. |
| Unapproved token | Paying in an unapproved token is refused. |
| Refund | The buyer can claim after the deadline, and only then. |
| Dispute | Only the buyer can raise one, and the owner resolves it. |
| Expired transaction | The merchant cannot claim during the buyer's refund window. |

## 6. Frontend

9. Update the web app on a **development branch**, not `main`.
10. Test the change on a **Vercel preview** deployment.
11. Merge to `main` only after the preview passes. Pushes to `main` deploy to production automatically.

## 7. After testing

12. Keep the old testnet contract (`0xd0D794E8ea1B7048a1E0F9afddB188a309EA6F66`) until v2 passes, so pilot evidence remains valid.
13. Record the new address, transaction hashes and commit in `docs/PILOT_EVIDENCE.md`.

## 8. Recovery

If any step fails:

- **Deployment fails:** nothing is live. Check the chain ID, the balance and the RPC, then retry on testnet.
- **Verification fails:** re-run verification with the same compiler version (0.8.24) and settings.
- **Smoke test fails:** stop. Do not approve more tokens or move to the frontend. Record the failing transaction, then fix on `v2-draft` and redeploy to a new address.
- **Anything unexpected moves funds:** stop, record everything, and tell the BOT Chain team before any further action.

## 9. Do not

- Do not touch the mainnet contract.
- Do not commit `.env`, private keys or recovery phrases.
- Do not use any deploy script that points at the v1 contract name without checking it first.
- Do not merge frontend changes to `main` without a passing preview.
