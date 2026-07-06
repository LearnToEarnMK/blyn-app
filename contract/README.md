# Blyn — Contracts

Hardhat project with the Solidity contracts the app deploys and interacts with on
Sepolia. Compiled artifacts are exported into the frontend for on-the-fly deployment
from the UI.

## Contracts

| File | Purpose |
|---|---|
| `contracts/PublicERC20.sol` | A mintable public ERC-20 (test underlying). Mints an initial supply to the deployer. |
| `contracts/CERC20Wrapper.sol` | ERC-7984 confidential wrapper over a public ERC-20 (shield / unshield). |
| `contracts/StandaloneCERC7984.sol` | A standalone ERC-7984 confidential token (no wrap/unwrap), for testing arbitrary confidential-token decryption. |

## Scripts

```bash
cd contract
npm install
npx hardhat compile
node scripts/export-artifacts.mjs   # export ABIs + bytecode into frontend/src/config/artifacts.ts
```

The frontend uses these artifacts in `frontend/src/config/artifacts.ts` to deploy a
new ERC-20 or ERC-7984 wrapper directly from the **Create** tab via the user's wallet.

## Requirements

- Node.js ≥ 22
- A Sepolia RPC and a funded deployer key (for standalone deployment/testing only —
  the app itself deploys from the connected browser wallet).
