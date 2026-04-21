# Tokenization Challenge (Speedrun Ethereum)

Built an ERC-721 NFT dApp with Scaffold-ETH 2 (Foundry + Next.js).  
Users can mint NFTs, transfer them, and verify ownership onchain.

## Overview

This project implements the Speedrun Ethereum Tokenization challenge:
- ERC-721 contract with OpenZeppelin extensions
- NFT metadata via IPFS URIs
- Frontend for minting, listing, and transferring NFTs
- Local and Sepolia deployment flow

## Tech Stack

- Scaffold-ETH 2
- Foundry
- Solidity (`^0.8.20`)
- Next.js / TypeScript
- Wagmi / Viem / RainbowKit
- OpenZeppelin Contracts

## Smart Contract

Main contract: `packages/foundry/contracts/YourCollectible.sol`

Implemented features:
- `mintItem(address to, string memory uri)`
- token counter (`tokenIdCounter`)
- IPFS base URI override
- ERC-721 multiple inheritance overrides:
  - `_update`
  - `_increaseBalance`
  - `tokenURI`
  - `supportsInterface`

## Local Development

From repository root, run each command in a separate terminal:

```bash
yarn chain
yarn deploy
yarn start
```

Then open [http://localhost:3000](http://localhost:3000).

## Test Contract

```bash
yarn test
```

## Sepolia Deployment

```bash
yarn generate
yarn account
yarn deploy --network sepolia
```

Set `targetNetwork` (or `targetNetworks`) to `chains.sepolia` in:
- `packages/nextjs/scaffold.config.ts`

Deploy frontend:

```bash
yarn vercel
```

Verify contract:

```bash
yarn verify --network sepolia
```

## Project Links

- **Live App (Vercel):** (https://gabal-amgb26f64-gabals-projects.vercel.app/)
- **Sepolia Contract:** https://sepolia.etherscan.io/address/0x6E91f4eC7CF8D1fD7e9988D8182b28b1eEEc1cCA#code
- **Etherscan Verification:** (https://sepolia.etherscan.io/address/0x6E91f4eC7CF8D1fD7e9988D8182b28b1eEEc1cCA)
- **Challenge Page:** [Speedrun Ethereum - Tokenization](https://speedrunethereum.com/challenge/tokenization)

## What I Learned

- Difference between fungible and non-fungible assets
- Why `_safeMint` is safer than `_mint`
- How ownership is verified with `ownerOf(tokenId)`
- Why gas is required for all state-changing transactions
- How Solidity resolves multiple inheritance with explicit overrides

## License

MIT