# Prometheus Labs · Founder portfolio

[Profile](https://github.com/BLOCKCHAINMORPHEUS) / Triniti Baldwin · Founder since 2022

These projects span my independent development, product builds and consulting work. Start with the part of the system you want to evaluate.

| Engineering question | Example |
| --- | --- |
| How does a trader go from a quote to a submitted swap? | [XDeX trading interface](https://github.com/BLOCKCHAINMORPHEUS/xdex-trading-platform/blob/main/client/src/pages/XBankTrading.tsx) |
| How can contributors split a payment without losing rounding differences? | [Offline revenue split example](examples/contributor-split.html) |
| How does a backend relay a blockchain request? | [XBank RPC service](https://github.com/BLOCKCHAINMORPHEUS/xbank-proxy) |

## [XDeX Terminal](https://xdexterminal.com/) · Full-stack development

I built the exchange across four layers: the trading interface, backend APIs, smart contracts and multichain integrations. I used Lovable for the UI.

The public [XDeX code tour](https://github.com/BLOCKCHAINMORPHEUS/xdex-trading-platform#code-tour) covers the XRPL EVM portion. In the [React trading screen](https://github.com/BLOCKCHAINMORPHEUS/xdex-trading-platform/blob/main/client/src/pages/XBankTrading.tsx), a trader can request a buy or sell quote before submitting a transaction. The [server routes](https://github.com/BLOCKCHAINMORPHEUS/xdex-trading-platform/blob/main/server/routes.ts) expose price, holder and liquidity pool data.

## XBank

### Claimable NFTs · XRP Ledger

I minted NFTs that customers could claim, buy and sell. The NFT represents a distinct asset. XBK is a separate fungible token. The ERC-20 logic below belongs to XBK.

### XBK · Solidity

I developed XBK for transfers from the XRPL EVM Sidechain to the XRP Ledger through Axelar. The Solidity implementation handles transfers, allowances, fee allocation and two pricing phases. The minimum-output checks let a buyer or seller set a floor on what they will accept.

### Holder payouts · JavaScript

```mermaid
flowchart LR
  A[Goldsky holder balances] --> B[Lambda worker]
  C[Pending reward pool] --> B
  B --> D[Calculate proportional shares]
  D --> E[Submit batches with ethers.js]
  E --> F[Wait for receipts]
```

The worker reads balances in pages, then allocates the available reward pool in proportion to eligible balances. For example, a holder with 3% of the eligible balance receives 3% of the pool before rounding. A receipt lets the worker track the outcome of each batch.

**Public code** · [RPC forwarding](https://github.com/BLOCKCHAINMORPHEUS/xbank-proxy) and [XDeX trading UI](https://github.com/BLOCKCHAINMORPHEUS/xdex-trading-platform/blob/main/client/src/pages/XBankTrading.tsx). These samples cover the application layer. This page does not publish the minting service, bridge configuration or payout credentials.

## Limitless DeFi · Solana and Rust

I started Limitless in 2023. My staking work covers deposits, bonded claims, withdrawals and restaking. I wrote an integration test to check the balance after fees and the seven-day vault lock. The [public repository](https://github.com/BLOCKCHAINMORPHEUS/limitlessdefi) contains a subset of the program.

## Frontend and protocol consulting

| Protocol | Engagement | Contribution |
| --- | --- | --- |
| Olympus DAO | Jan–Jun 2021 | Frontend development and yield sustainability consulting |
| Wonderland TIME | Aug 2021–Feb 2022 | UI development and evaluation of yield strategies |

The [Wonderland fork](https://github.com/BLOCKCHAINMORPHEUS/wonderland-frontend) provides context for the application. Its upstream commit history includes work by many contributors.
