# Blyn — Submission

Confidential-token wallet & DeFi app on Zama FHE / ERC-7984, Sepolia testnet.

## 1. GitHub repository (public, open-source)
- Full application source code (this repository): `frontend/` (React + TS app) and
  `contract/` (Hardhat: ERC-20, ERC-7984 wrapper, standalone ERC-7984).
- See [`README.md`](./README.md) for the live URL, supported networks, how registry
  data is sourced, how to add a new ERC-20 ↔ ERC-7984 pair, and deployment scripts.

## 2. Live deployment
- **https://www.blyn.cloud/**
- Connect an EVM wallet on **Sepolia** and use every feature: browse the registry,
  faucet, shield, decrypt, unshield, and decrypt arbitrary ERC-7984 tokens.

## 3. Demonstration video (≤ 3 minutes, real-person pitch)
Shows, in order:
1. Browsing the registry of official cTokenMocks.
2. Claiming tokens from the Sepolia faucet.
3. Wrapping (shielding) a cTokenMock.
4. Decrypting the resulting ERC-7984 balance (EIP-712 permit + user-decrypt).
5. Unwrapping (unshielding) back to the public ERC-20.
6. Decrypting an arbitrary ERC-7984 token outside the registry.
7. A brief explanation of how a new ERC-20 ↔ ERC-7984 pair is added.

- Video link: `TODO: add video URL`

## 4. X (Twitter) post
- Thread / article introducing Blyn: `TODO: add X post URL`

---

### Judging-criteria map
- **Coverage** — all official Sepolia cTokenMocks are read from the on-chain Wrappers
  Registry and surfaced with metadata/prices (`frontend/src/lib/registry.ts`).
- **Correctness** — wrap/unwrap/user-decrypt run against Sepolia; EIP-712 permit is
  signed via the wallet and passed to Zama's user-decrypt (`frontend/src/lib/sdk.ts`).
- **Extensibility** — add a pair by address (auto-detected on-chain), deploy one from
  the UI, or add a config entry; documented in `README.md`.
- **UX** — approvals are sequenced with a live step indicator, wrong-network state
  puts the reason on the CTA ("Switch to Sepolia"), errors surface inline.
- **Code quality** — TypeScript throughout, typed config, unit tests
  (`npm test`), clear module boundaries under `frontend/src/lib` and `config`.
- **Production-readiness** — stable Vercel deployment at https://www.blyn.cloud/.
