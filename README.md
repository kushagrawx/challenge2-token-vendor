# Token Vendor

An ERC-20 token (**GLD**) with a vending-machine contract that **sells it for ETH, buys it back, and lets the owner withdraw the ETH**. It's deployed on Sepolia, with a verified contract and a live frontend.

**Live app:** https://token-vendor-kushagra.vercel.app/
**Vendor contract (verified):** [0xC027eD454B8099aeF0703c83035345845D6E9198](https://sepolia.etherscan.io/address/0xC027eD454B8099aeF0703c83035345845D6E9198#code)
**Token contract (verified):** [0xe104D3D3fb71E1BBF9118F1e113dd044551Ad77b](https://sepolia.etherscan.io/address/0xe104D3D3fb71E1BBF9118F1e113dd044551Ad77b#code)

Built as part of [Speedrun Ethereum](https://speedrunethereum.com), Challenge: Token Vendor.

![Token Vendor app](./image.png)

## What it does

- **Buy:** send ETH to the Vendor and receive GLD at a fixed rate of **100 GLD per 1 ETH**.
- **Sell back:** approve the Vendor, then sell GLD back for ETH at the same rate.
- **Transfer:** send GLD to any address from the UI.
- **Owner withdraw:** only the owner can withdraw the ETH held by the Vendor.
- **Events:** every purchase and sale is logged as an on-chain event and listed on the Events page.

## How it works

| Contract | Role |
| --- | --- |
| `YourToken.sol` | OpenZeppelin ERC-20 named "Gold" (GLD). The constructor mints a **fixed supply of 1,000 GLD** and there is no other mint function, so supply can never increase. |
| `Vendor.sol` | Holds the token inventory and the ETH. Provides `buyTokens()`, `sellTokens(amount)` and `withdraw()`. Uses OpenZeppelin `Ownable` for access control. |

### Buying

`buyTokens()` is `payable`. It rejects 0 ETH, computes `msg.value * tokensPerEth`, checks the Vendor has enough tokens, transfers them to the buyer and emits `BuyTokens`.

### Selling back (the approve pattern)

Selling takes two transactions, because a contract can't take tokens from a wallet on its own:

1. The user calls `approve(vendor, amount)` on the token, which records an allowance and moves nothing.
2. The user calls `sellTokens(amount)` on the Vendor. The Vendor uses `transferFrom` to pull the tokens against that allowance, then sends back `amount / tokensPerEth` ETH and emits `SellTokens`.

If the allowance is too small, the token contract reverts the whole transaction.

### Errors and safety

- Custom errors (`InvalidEthAmount`, `InsufficientVendorTokenBalance`, `InvalidTokenAmount`, `InsufficientVendorEthBalance`, `EthTransferFailed`) instead of revert strings.
- ETH is sent with `call` and the result is checked, instead of `transfer`, which can fail from gas-stipend limits.
- `withdraw()` is restricted with `onlyOwner`.

## Tech stack

- **Smart contracts:** Solidity, [Foundry](https://book.getfoundry.sh/), OpenZeppelin
- **Frontend:** Next.js, TypeScript, wagmi, viem, RainbowKit
- **Framework:** [Scaffold-ETH 2](https://scaffoldeth.io)
- **Network:** Sepolia testnet
- **Hosting:** Vercel

## Run it locally

Requirements: Node 22.13 or newer, Yarn, Git and [Foundry](https://book.getfoundry.sh/getting-started/installation).

```sh
git clone https://github.com/YOUR_GITHUB_USERNAME/token-vendor.git
cd token-vendor
yarn install
```

Use three terminals:

```sh
yarn chain                                    # local blockchain
yarn deploy --file DeployYourToken.s.sol      # deploy the contracts locally
yarn start                                    # frontend at http://localhost:3000
```

Open `http://localhost:3000`, use the faucet button to get local test ETH, and try buying, approving and selling.

### Tests

```sh
yarn test
```

## Deploying

Contracts are deployed to Sepolia with a Foundry keystore account:

```sh
yarn deploy --network sepolia --file DeployYourToken.s.sol --keystore <your-keystore>
yarn verify --network sepolia --file DeployYourToken.s.sol
```

Set `targetNetwork: chains.sepolia` in `packages/nextjs/scaffold.config.ts` and run `yarn vercel --prod` to publish the frontend. API keys go in `packages/foundry/.env` and `packages/nextjs/.env.local`, which are gitignored.

## Design notes and trade-offs

- **The owner can withdraw all of the Vendor's ETH.** That's a trust assumption: if the owner empties it, sell-backs revert with `InsufficientVendorEthBalance`. A stricter design would remove the withdraw so the ETH backing the token can't be drained.
- **Fixed price.** The rate is a constant (100 GLD per ETH), so there's no price discovery. A bonding curve would be the next step.
- **Rounding on sells.** Selling uses integer division, so sell amounts that aren't a multiple of 100 wei leave a few wei of dust.
- **Testnet only.** This is a learning project. It hasn't been audited and isn't meant to hold real funds.

## What I learned

- How ERC-20 balances and allowances live in the token contract, not in the Vendor.
- Why `approve` + `transferFrom` is needed for contract-initiated token pulls, and how to limit the risk by approving only the amount needed.
- Contract-to-contract calls, custom errors and events.
- The full path from local Anvil testing to a verified Sepolia deployment and a live frontend.

## License

MIT
