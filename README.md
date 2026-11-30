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

Solana, Sui, Tron and TON each run on their own site with their own tool set, and Solana has the widest non-EVM coverage. BNB Chain runs the full EVM suite; the other EVM networks cover the core creation, liquidity and lock tools.

### Solana — [sol.gtokentool.com](https://sol.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=solana)

- **Token creation** — standard SPL tokens, Token-2022 tokens with a transaction tax, and holder-rewards tokens; generate a vanity mint address before deploy; clone an existing token with the same supply and metadata. [Token creator](https://sol.gtokentool.com/Token/createToken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-token-create) · [Vanity address](https://sol.gtokentool.com/walletManagement/LiangHao?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-vanity) · [Clone token](https://sol.gtokentool.com/Token/cloneToken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-clone)
- **Token management** — update name, symbol and logo URI, mint more supply, revoke mint and freeze authority, freeze accounts, burn tokens, withdraw Token-2022 fees, export a holder snapshot, and scan a token for risks. [Token console](https://sol.gtokentool.com/Token/management?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-console) · [Holder snapshot](https://sol.gtokentool.com/Token/Snapshot?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-snapshot) · [Security scan](https://sol.gtokentool.com/Token/audit?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-audit)
- **NFTs** — mint NFTs and manage the collection afterwards. [NFT mint](https://sol.gtokentool.com/nft-mint?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-nft)
- **Liquidity and locks** — create a pool, remove or batch-remove liquidity, burn LP tokens, and lock tokens or LP with an on-chain unlock time. [Create pool](https://sol.gtokentool.com/liquidityManagement/CreatePool?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-create-pool) · [Remove liquidity](https://sol.gtokentool.com/liquidityManagement/remove?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-remove-liquidity) · [Lock tokens](https://sol.gtokentool.com/locks/createLock?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-lock)
- **Batch tools** — send tokens to many wallets, run a multi-wallet transfer, sweep many wallets into one, batch-generate wallets and migrate assets to fresh wallets. [Batch transfer](https://sol.gtokentool.com/batchTool/batchTransfer?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-batch-transfer) · [Sweep](https://sol.gtokentool.com/batchTool/gather?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-sweep) · [Batch wallets](https://sol.gtokentool.com/walletManagement/batchCreateWallet?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-batch-wallets) · [Migrate assets](https://sol.gtokentool.com/walletManagement/migrateAssets?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-migrate-assets)
- **Presales** — launch an IDO with its own page; buyers join from the page and receive tokens when it ends. [IDO page](https://sol.gtokentool.com/ido?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-ido)
- **Distribution tools** — target buys that move tokens into chosen wallets, auto-freeze and quick freeze for addresses, and a copy-sell bot that follows a target token's buying activity and sells by your preset rules. [Target buy](https://sol.gtokentool.com/market/buyToDesignatedAddress?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-target-buy) · [Auto freeze](https://sol.gtokentool.com/market/autoFreeze?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-auto-freeze) · [Copy-sell bot](https://sol.gtokentool.com/market/followUpSell?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-copy-sell)
- **Volume tools** — volume bots across Raydium, Pump.fun, Jup and Letsbonk, plus anti-sandwich volume, auto-sell and multi-thread selling. [Volume bots](https://sol.gtokentool.com/market/jupMarket?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-volume)
- **Pump and Letsbonk** — bundle launch and buy, one-click buy and sell, new-address buys, micro-trading, and migrate-and-buy. [Bundle launch](https://sol.gtokentool.com/pump/bundle?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-pump-bundle) · [Buy](https://sol.gtokentool.com/pump/pumpBuy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-pump-buy) · [Sell](https://sol.gtokentool.com/pump/pumpSell?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-pump-sell) · [Migrate and buy](https://sol.gtokentool.com/pump/pumpMigrationAndBuy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-pump-migrate)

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

- **Token creation** — create a Sui coin, mint more supply, update name, symbol and icon, burn tokens, and block or unblock addresses. [Token creator](https://sui.gtokentool.com/Token/createToken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-create) · [Mint](https://sui.gtokentool.com/Token/mint?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-mint) · [Burn](https://sui.gtokentool.com/Token/burn?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-burn) · [Block addresses](https://sui.gtokentool.com/Token/block?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-block)
- **Liquidity** — create a Cetus pool, add liquidity and remove liquidity. [Create pool](https://sui.gtokentool.com/LiquidityManagement/createPool?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-create-pool) · [Add liquidity](https://sui.gtokentool.com/LiquidityManagement/addLiquidity?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-add-liquidity) · [Remove liquidity](https://sui.gtokentool.com/LiquidityManagement/removeLiquidity?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-remove-liquidity)
- **Batch tools** — batch transfer, sweep many wallets into one, relay through fresh wallets, and batch-generate wallets. [Batch transfer](https://sui.gtokentool.com/batchTool/batchTransfer/Token?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-batch-transfer) · [Sweep](https://sui.gtokentool.com/batchTool/batchTransfer/manyToOne?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-sweep) · [Relay transfer](https://sui.gtokentool.com/batchTool/batchTransfer/relay?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-relay) · [Batch wallets](https://sui.gtokentool.com/walletManagement/batchCreateWallet?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-batch-wallets)
- **Volume bot** — trade from selected wallets on a set interval. [Volume bot](https://sui.gtokentool.com/market?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-volume)

### Tron — [tron.gtokentool.com](https://tron.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron)

- **Token creation** — create a TRC-20 token and publish its source so holders can verify it. [Token creator](https://tron.gtokentool.com/createToken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-create)
- **Batch tools** — batch transfers to many addresses, and batch sweeping from many wallets into one. [Batch transfer](https://tron.gtokentool.com/batchSender?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-batch-send) · [Batch sweep](https://tron.gtokentool.com/collect?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-collect)
- **Wallets and fees** — batch-generate wallets, and rent energy so transfers cost less than paying in TRX. [Batch wallets](https://tron.gtokentool.com/wallet?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-wallets) · [Energy rental](https://tron.gtokentool.com/energy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-energy)

### TON — [ton.gtokentool.com](https://ton.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton)

- **Token creation** — create a Jetton and manage it afterwards. [Token creator](https://ton.gtokentool.com/create?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-create) · [Token console](https://ton.gtokentool.com/management?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-console)
- **Batch tools** — multisender, batch-generated wallets, and a sweeper that collects from many wallets into one. [Multisender](https://ton.gtokentool.com/send?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-multisender) · [Batch wallets](https://ton.gtokentool.com/send?tab=2&utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-batch-wallets) · [Batch sweep](https://ton.gtokentool.com/collection?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-sweeper)
- **Liquidity** — create a STON.fi pool, add or remove liquidity, and burn LP tokens. [Create pool](https://ton.gtokentool.com/fluidity/create?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-create-pool) · [Add liquidity](https://ton.gtokentool.com/fluidity/add?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-add-liquidity) · [Remove liquidity](https://ton.gtokentool.com/fluidity/remove?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-remove-liquidity) · [Burn LP](https://ton.gtokentool.com/fluidity/burn?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-burn-lp)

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
