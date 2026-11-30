<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-b-dark.png">
    <img src="./assets/logo-b.png" alt="GTokenTool" width="240">
  </picture>
</p>

<p align="center">
  <strong>Multi-chain token launch and operations toolkit.</strong><br>
  <sub>No code required — connect a wallet and deploy in minutes.</sub>
</p>





<p align="center">
  <b>English</b> · <a href="docs/lang/README.zh-CN.md">简体中文</a> · <a href="docs/lang/README.zh-TW.md">繁體中文</a> · <a href="docs/lang/README.ja.md">日本語</a> · <a href="docs/lang/README.ko.md">한국어</a> · <a href="docs/lang/README.vi.md">Tiếng Việt</a><br>
  <a href="docs/lang/README.id.md">Bahasa Indonesia</a> · <a href="docs/lang/README.es.md">Español</a> · <a href="docs/lang/README.pt-BR.md">Português</a> · <a href="docs/lang/README.ru.md">Русский</a> · <a href="docs/lang/README.ar.md">العربية</a> · <a href="docs/lang/README.fr.md">Français</a><br>
  <a href="docs/lang/README.de.md">Deutsch</a> · <a href="docs/lang/README.tr.md">Türkçe</a> · <a href="docs/lang/README.it.md">Italiano</a> · <a href="docs/lang/README.nl.md">Nederlands</a> · <a href="docs/lang/README.hi.md">हिन्दी</a>
</p>

---

## Features

- **Token launch** — standard, tax, holder-rewards, compounding and ERC-314 types on multiple chains
- **Liquidity management** — create, add and remove V2 liquidity on mainstream DEXes
- **Token and LP locks** — unlock times are verifiable on-chain
- **Batch transfers and airdrops** — send tokens or NFTs to hundreds of addresses per transaction
- **Presales, IDOs and staking** — launch pages, presale management, staking pools and NFT staking
- **Volume bots and copy trading** — manage trading volume and mirror target wallets
- **Holder snapshots and token management** — export holders, edit token settings, revoke authorities
- **AI Skills** — call on-chain tools directly from an AI assistant

## Chains

**EVM** — [BNB Chain](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-bnb-chain&chainId=56) · [Ethereum](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-ethereum&chainId=1) · [Base](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-base&chainId=8453) · [Arbitrum One](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-arbitrum&chainId=42161) · [Polygon](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-polygon&chainId=137) · [opBNB](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-opbnb&chainId=204) · [Core](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-core&chainId=1116) · [X Layer](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-xlayer&chainId=196) · [Conflux eSpace](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-conflux&chainId=1030) · [ApeChain](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-apechain&chainId=33139) · [Morph](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-morph&chainId=2818) · [Robinhood Chain](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-robinhood&chainId=4663) · [ARC](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-arc&chainId=5042)

**Non-EVM** — <a href="https://sol.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme">Solana</a> · <a href="https://sui.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme">Sui</a> · <a href="https://tron.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme">Tron</a> · <a href="https://ton.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme">TON</a>

> BNB Chain is the primary network: membership and bonding-curve tools run on BNB Chain mainnet only. Some batch tools are available on BNB Chain and Solana only. On an unsupported chain the interface stays browsable, but write actions are disabled with a prompt to switch.

## Tools by chain

BNB Chain runs the full EVM suite, the other EVM networks cover the core creation, liquidity and lock tools, and the non-EVM chains — Solana, Sui, Tron and TON — each run on their own site with their own tool set. Solana has the widest non-EVM coverage.

### Solana — [sol.gtokentool.com](https://sol.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=solana)

- **Token creation** — standard SPL tokens, Token-2022 tokens with a transaction tax, and holder-rewards tokens; optional vanity addresses for the mint address; clone an existing token with the same supply and metadata.
- **Token management** — update name, symbol and logo URI, mint additional supply, burn tokens, revoke mint and freeze authority, freeze or block single wallets, export a holder snapshot, and mint NFTs.
- **Presales** — create a presale with its own page; buyers join from the page and receive tokens when it ends.
- **Distribution tools** — target buys that move tokens into chosen wallets, auto-freeze and quick freeze for addresses, and a copy-sell bot that follows a target token's buying activity and sells by your preset rules.
- **Volume tools** — Raydium, Pump.fun, Jup and Letsbonk (via Jup) volume bots, anti-sandwich volume, auto-sell, multi-thread selling and micro-trading.
- **Pump and Letsbonk** — create and bundle buy, one-click buy and sell, bundle buy and sell, new-address buys, migrate and buy.

### EVM networks — 13 chains

- **Create tokens** — standard, tax, holder-rewards, compounding and ERC-314 types, each with its own parameter form and fee shown before signing. [Token creator](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=token-creator)
- **Liquidity** — create a V2 pool with a first buy in the same transaction, add or remove liquidity on the main V2 and V3 DEXes, and swap stablecoins in stable pools. [Create pool](https://www.gtokentool.com/createLiquidityAndBuy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=liquidity-first-buy) · [Add / remove liquidity](https://www.gtokentool.com/addliquidity?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=add-remove-liquidity) · [Stablecoin swap](https://www.gtokentool.com/stableSwap?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=stablecoin-swap)
- **Locks** — lock your own tokens or LP tokens; the unlock time is written on-chain and verifiable by anyone. [Token lock](https://www.gtokentool.com/tokenlock?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=token-lock) · [LP lock](https://www.gtokentool.com/lplock?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=lp-lock)
- **Batch tools** — send tokens to hundreds of wallets in one transaction with CSV import, batch-send NFTs, and buy from several wallets in the same block with a bundle. [Multisender](https://www.gtokentool.com/sendertoken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=multisender) · [Batch NFTs](https://www.gtokentool.com/sendernft?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=batch-nfts) · [Same-block bundle](https://www.gtokentool.com/bundle?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=same-block-bundle)
- **Token management** — edit name, symbol and socials, renounce mint and freeze authority, export a holder snapshot, and grow the holder count by adding fresh addresses on every transfer. [Token console](https://www.gtokentool.com/managetokens?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=token-console) · [Holder snapshot](https://www.gtokentool.com/fwlist?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=holder-snapshot) · [Grow holders](https://www.gtokentool.com/increaseAddr?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=grow-holders)
- **Presales and staking** — launch an IDO with its own page, browse all presales, and run staking pools and NFT staking. [IDO](https://www.gtokentool.com/idov2?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ido) · [IDO list](https://www.gtokentool.com/idov2/list?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ido-list) · [Staking](https://www.gtokentool.com/mining?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=staking) · [NFT staking](https://www.gtokentool.com/pledgeNFT?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=nft-staking)
- **Trading tools** — volume bots that trade a token on your schedule, copy trading that mirrors a target wallet, and Flap / Four bonding-curve launches on BNB Chain. [Volume bots](https://www.gtokentool.com/bot?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=volume-bots) · [Flap](https://www.gtokentool.com/flap?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=flap) · [Four](https://www.gtokentool.com/FourSell?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=four)
- **NFT and inscriptions** — deploy an NFT collection, mint in batch, and inscribe data on-chain. [NFT creator](https://www.gtokentool.com/nft?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=nft-creator) · [Inscriptions](https://www.gtokentool.com/createInscription?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=inscriptions)

### Sui — [sui.gtokentool.com](https://sui.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui)

- **Token creation** — create a Sui coin, mint more supply, update name, symbol and icon, revoke the treasury cap, and burn tokens.
- **Wallet control** — block or unblock addresses, and batch-generate wallets for distribution.
- **Batch transfers** — send a token to many addresses in one run.
- **Cetus pools** — create a pool with a first buy, add and remove liquidity, lock LP, and open stable pools.
- **NFT and volume** — mint a Sui NFT collection, and run a volume bot on Sui.

### Tron — [tron.gtokentool.com](https://tron.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron)

- **Token creation** — create a TRC-20 token and publish its source so holders can verify it.
- **Batch tools** — batch transfers to many addresses, and batch sweeping from many wallets into one.
- **Liquidity and volume** — provide liquidity on SUNswap, and run a volume bot on Tron.

### TON — [ton.gtokentool.com](https://ton.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton)

- **Token creation** — create a Jetton on TON.
- **Batch transfers** — send Jettons to many addresses in one run.
- **Pool guides** — step-by-step guides for STON.fi liquidity tokens and locking pools through TonRaffles.

> Tool coverage differs by chain: membership and bonding-curve tools run on BNB Chain mainnet only, and some batch tools are available on BNB Chain and Solana only. On a chain without a given tool the page stays browsable, but write actions are disabled with a prompt to switch.

## Get started

1. **Connect a wallet** — MetaMask, OKX Wallet, TokenPocket, or a mobile wallet browser
2. **Pick a chain and a token type** — standard, tax, holder-rewards, compounding and more
3. **Set the parameters and deploy** — confirm the fee before signing; failed deployments are not charged

## Docs

- [Documentation](https://docs.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=docs) — step-by-step guides for every tool
- [Contract source](https://github.com/GTokenTool/GTokenTool-Contract) — Solidity contracts used by the platform
- [AI Skills](https://github.com/GTokenTool/GTokenTool-AI-Skills) — agent skills for Binance Agentic Wallet

## Security

- Contracts are internally reviewed. No third-party audit report is provided — the public source is the reference.
- Report vulnerabilities privately per [SECURITY.md](./SECURITY.md). Never post private keys, seed phrases or API keys in public issues.

<details>
<summary><strong>Full tool list</strong></summary>

| Area | Tools |
| --- | --- |
| Create | [Token creator](https://www.gtokentool.com/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=token-creator) · [Liquidity + first buy](https://www.gtokentool.com/createLiquidityAndBuy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=liquidity-first-buy) · [Stablecoin swap](https://www.gtokentool.com/stableSwap?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=stablecoin-swap) |
| Manage | [Token console](https://www.gtokentool.com/managetokens?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=token-console) · [Holder snapshot](https://www.gtokentool.com/fwlist?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=holder-snapshot) · [Grow holders](https://www.gtokentool.com/increaseAddr?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=grow-holders) |
| Liquidity & locks | [Add / remove liquidity](https://www.gtokentool.com/addliquidity?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=add-remove-liquidity) · [Token lock](https://www.gtokentool.com/tokenlock?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=token-lock) · [LP lock](https://www.gtokentool.com/lplock?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=lp-lock) |
| Batch tools | [Multisender](https://www.gtokentool.com/sendertoken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=multisender) · [Batch NFTs](https://www.gtokentool.com/sendernft?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=batch-nfts) · [Same-block bundle](https://www.gtokentool.com/bundle?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=same-block-bundle) |
| Launch & stake | [IDO](https://www.gtokentool.com/idov2?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ido) · [IDO list](https://www.gtokentool.com/idov2/list?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ido-list) · [Staking](https://www.gtokentool.com/mining?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=staking) · [NFT staking](https://www.gtokentool.com/pledgeNFT?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=nft-staking) |
| Trading & volume | [Volume bots](https://www.gtokentool.com/bot?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=volume-bots) · [Flap](https://www.gtokentool.com/flap?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=flap) · [Four](https://www.gtokentool.com/FourSell?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=four) |
| NFT & inscriptions | [NFT creator](https://www.gtokentool.com/nft?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=nft-creator) · [Inscriptions](https://www.gtokentool.com/createInscription?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=inscriptions) |

</details>

---

<p align="center">
  <sub>For informational purposes only — not investment advice. Launching and trading tokens carries risk.</sub>
</p>
