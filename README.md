# Blyn — Confidential Token Wallet & DeFi App

Blyn is a privacy-first wallet and DeFi app for **confidential tokens**, built on
[Zama](https://zama.ai)'s FHE stack and the **ERC-7984** confidential-token standard.
It lets you shield public ERC-20 tokens into their encrypted on-chain counterparts,
unshield them back, send confidentially, decrypt your own balances, and mint test
tokens from the official Sepolia faucet — over a browsable registry of official
confidential wrappers plus any custom pairs you add.

## 🔗 Live deployment

- **App:** https://www.blyn.cloud/
- Connect an EVM wallet on **Sepolia**, and every feature works end-to-end.

## 🌐 Supported networks

| Network | Chain ID | Role |
|---|---|---|
| Ethereum **Sepolia** testnet | `11155111` | Primary network — registry, faucet, wrap/unwrap, decrypt |

- RPC (read): `https://ethereum-sepolia-rpc.publicnode.com`
- Wrappers Registry: [`0x2f0750Bbb0A246059d80e94c454586a7F27a128e`](https://sepolia.etherscan.io/address/0x2f0750Bbb0A246059d80e94c454586a7F27a128e)
- Explorer: Etherscan (`https://sepolia.etherscan.io`)

The app is Sepolia-only. When a connected wallet is on the wrong network, primary
actions are disabled and the button label reads **"Switch to Sepolia"**.

## ✨ Features

- **Browse the registry** — reads the on-chain Wrappers Registry and surfaces every
  official cTokenMock (USDC, USDT, WETH, ZAMA, XAUt, tGBP, BRON) with live prices.
- **Faucet** — mint mock ERC-20 test tokens (limit 1,000,000 per call).
- **Shield (wrap)** — approve + wrap an ERC-20 into its confidential ERC-7984 token,
  with a step-by-step progress indicator shown only while running.
- **Decrypt** — reveal your own confidential balance via an EIP-712 permit + Zama's
  user-decrypt. Encrypted balances render as `****` until decrypted.
- **Unshield (unwrap)** — request an unwrap and finalize it back to the public ERC-20.
- **Decrypt any ERC-7984** — paste any confidential-token address (even outside the
  registry); the app detects the token type on-chain and decrypts it the same way.
- **Add / Create tokens** — register an existing pair by address, or deploy a real
  ERC-20 / ERC-7984 wrapper straight from the UI.
- **Activity log** — a local, per-browser history of wrap/unwrap/decrypt/faucet/send.

## 🗂 How registry data is sourced

The dashboard loads pairs in `frontend/src/lib/registry.ts`:

1. **On-chain registry** — calls `getTokenConfidentialTokenPairs()` on the Wrappers
   Registry contract (with a length + slice fallback for older ABIs).
2. **Curated config** — merges the on-chain pairs with `officialPairs.ts` (the known
   official cTokenMocks, with icons/metadata) and any `localPairs.ts` entries.
3. **Filtering** — registry-only third-party entries are dropped so the app shows a
   clean, known token set; only `official` + `local` sourced pairs are surfaced.
4. **Per-pair metadata** — for each pair it reads `name`/`symbol`/`decimals`, the
   wrapper `rate()`, and `isConfidentialTokenValid()` to decide if it is actionable.

Confidential balances are read via `confidentialBalanceOf()` (ERC-7984) and decrypted
lazily through the Zama relayer SDK, cached per chain/wallet/token/handle.

## ➕ Adding a new ERC-20 ↔ ERC-7984 pair

Three paths, from quickest to most permanent:

1. **Add an existing token (no code)** — in the app, open **Add token**, paste an
   ERC-20 or ERC-7984 address. The app auto-detects the kind on-chain
   (`detectAddedTokenKind` in `registry.ts`): a token exposing `underlying()` is a
   wrapper, one exposing `confidentialBalanceOf()` is a standalone ERC-7984, otherwise
   a plain ERC-20. Added tokens persist in local storage.

2. **Create/deploy a new pair (no local code)** — open **Create new**: deploy a public
   ERC-20 (mints an initial supply to you), or deploy an ERC-7984 wrapper for a chosen
   underlying. Both deploy real contracts to Sepolia from your wallet using the
   artifacts in `frontend/src/config/artifacts.ts`.

3. **Bake a pair into the curated list (code)** — add an entry to
   `frontend/src/config/officialPairs.ts` (or `localPairs.ts`):

   ```ts
   {
     id: "cxyz-mock",
     source: "official",
     underlyingAddress: "0x...",      // ERC-20
     confidentialAddress: "0x...",    // ERC-7984 wrapper
     underlying: { name: "XYZ Mock", symbol: "XYZMock", decimals: 18, iconUrl: "/tokens-icon/XYZ.svg" },
     confidential: { name: "Confidential XYZ Mock", symbol: "cXYZMock", decimals: 6, iconUrl: "/tokens-icon/XYZ.svg" },
     supportsFaucet: true
   }
   ```

   Drop a matching icon into `frontend/public/tokens-icon/` (or map the address in
   `frontend/src/lib/tokenIcons.ts`) and it appears on the dashboard automatically.

## 🚀 Run locally

Requires **Node.js ≥ 22**.

```bash
cd frontend
npm install
cp .env.example .env.local     # set VITE_PRIVY_APP_ID=<your Privy app id>
npm run dev                    # http://127.0.0.1:5173
```

Other scripts:

```bash
npm run build          # type-check (tsc -b) + production build (vite)
npm run preview        # preview the production build
npm test               # unit tests (amounts, registry merge, dashboard rows, icons, prices)
npm run test:sepolia   # optional read-only Sepolia smoke test (see .env.test.local.example)
```

### Environment variables

| Var | Where | Purpose |
|---|---|---|
| `VITE_PRIVY_APP_ID` | `frontend/.env.local` | Privy app id for wallet connection |

`.env.example` and `.env.test.local.example` are safe templates — real `.env.local`
files are never committed.

## 📦 Deployment

Deployed on Vercel. Build config lives in `vercel.json` at the repo root:

```json
{
  "buildCommand": "cd frontend && npm install && npm run build",
  "outputDirectory": "frontend/dist",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

Deploy with the Vercel CLI from the repo root:

```bash
npx vercel          # preview deployment
npx vercel --prod   # production (https://www.blyn.cloud/)
```

Set `VITE_PRIVY_APP_ID` in the Vercel project's environment variables.

## 🛠 Tech stack

- **Frontend:** React + TypeScript + Vite
- **Wallet:** Privy (`@privy-io/react-auth`), wallet-only login, Sepolia-only
- **Chain I/O:** viem
- **FHE / confidential:** `@zama-fhe/relayer-sdk` (init, EIP-712 permit, user-decrypt)
- **Contracts:** Solidity (ERC-20, ERC-7984 wrapper, standalone ERC-7984) via Hardhat

## 📁 Repository layout

```
frontend/          React + TS app
  src/config/      chains, registry address, official pairs, ABIs, artifacts
  src/lib/         registry loader, transactions, Zama SDK, amounts, prices, storage
  src/App.tsx      all screens (dashboard, shield/unshield, send, faucet, activity)
  public/          favicons, token icons
contract/          Hardhat project
  contracts/       PublicERC20.sol, CERC20Wrapper.sol, StandaloneCERC7984.sol
  scripts/         artifact export
vercel.json        Vercel build config
```

## 📄 License

MIT.
"# blyn-app" 
