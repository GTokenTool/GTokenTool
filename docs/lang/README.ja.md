<p align="center">
  <img src="../../assets/logo-c.png" alt="GTokenTool" width="120">
</p>

<p align="center">
  <strong>マルチチェーンのトークン発行・管理ツールキット。</strong><br>
  <sub>コードを書かずに、ウォレットを接続して数分でデプロイできます。</sub>
</p>

<p align="center">
  <a href="../../README.en.md">English</a> ·
  <a href="../../README.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <b>日本語</b> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.id.md">Bahasa Indonesia</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.ar.md">العربية</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.it.md">Italiano</a> ·
  <a href="README.nl.md">Nederlands</a> ·
  <a href="README.hi.md">हिन्दी</a>
</p>

---

## 概要

GTokenTool はコード不要でトークンの発行と運用ができるプラットフォームです。ウォレットを接続し、チェーンとトークンの種類を選ぶだけで数分でデプロイ。同じアカウントで流動性の追加とロック、複数ウォレットへのエアドロップ、プレセールやステーキングの運用、出来高管理やコピートレードまで行えます。13 の EVM チェーンに加え、Solana、Sui、Tron、TON に対応しています。

## クイックアクセス

| チェーン | サイト | 強み |
| --- | --- | --- |
| EVM（BNB Chain、Ethereum、Base、Arbitrum など 13 チェーン） | [gtokentool.com](https://www.gtokentool.com/ja?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=entry-evm) | **13 の EVM チェーンを一か所で**：発行・プール・ロック・一括送金・プレセールを同一アカウントで |
| Solana | [sol.gtokentool.com](https://sol.gtokentool.com?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=entry-sol) | **対応が最も充実**：Pump のバンドル発行、コピーセル bot、ターゲット買い、出来高 bot など |
| Sui | [sui.gtokentool.com](https://sui.gtokentool.com/ja?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=entry-sui) | **Cetus のプール作成と LP ロック**、ほかに一括ツールと出来高 bot |
| Tron | [tron.gtokentool.com](https://tron.gtokentool.com/ja?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=entry-tron) | **一括送金と集約**、エネルギー租用で TRC-20 の送金コストを抑えられる |
| TON | [ton.gtokentool.com](https://ton.gtokentool.com/ja?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=entry-ton) | **Jetton 発行と STON.fi プール**、ほかに一括送金 |

## 対応チェーン

**EVM** — [BNB Chain](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-bnb-chain&chainId=56) · [Ethereum](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-ethereum&chainId=1) · [Base](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-base&chainId=8453) · [Arbitrum One](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-arbitrum&chainId=42161) · [Polygon](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-polygon&chainId=137) · [opBNB](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-opbnb&chainId=204) · [Core](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-core&chainId=1116) · [X Layer](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-xlayer&chainId=196) · [Conflux eSpace](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-conflux&chainId=1030) · [ApeChain](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-apechain&chainId=33139) · [Morph](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-morph&chainId=2818) · [Robinhood Chain](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-robinhood&chainId=4663) · [ARC](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=chain-arc&chainId=5042)

**非 EVM** — [Solana](https://sol.gtokentool.com?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=solana) · [Sui](https://sui.gtokentool.com/ja?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui) · [Tron](https://tron.gtokentool.com/ja?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron) · [TON](https://ton.gtokentool.com/ja?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton)

> チェーンによって使えるツールは異なります。メンバーシップと出来高ボット、内盤（Flap / Four）、同一ブロックのバンドルは BNB Chain メインネットのみで提供されます。未対応チェーンでもページは閲覧できますが、主要な操作ボタンは無効になり、切り替えを促すメッセージが表示されます。

![GTokenTool homepage](img/home-ja.jpg)

## チェーン別のツール

Solana、Sui、Tron、TON はそれぞれ専用サイトと独自のツール群を持ち、Solana が最も充実しています。BNB Chain は EVM ツール一式を提供し、他の EVM チェーンは発行・流動性・ロックなどの主要ツールをカバーします。

### Solana

- **トークン作成** — 標準 SPL、取引税付き Token-2022、ホルダー還元トークン。バニティアドレスの生成、供給量とメタデータを引き継いだクローン作成にも対応。 [トークン作成](https://sol.gtokentool.com/Token/createToken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-token-create) · [バニティアドレス](https://sol.gtokentool.com/walletManagement/LiangHao?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-vanity) · [クローン作成](https://sol.gtokentool.com/Token/cloneToken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-clone)
- **トークン管理** — 名称・シンボル・アイコン URI の更新、追加発行、ミント/フリーズ権限の放棄、アカウント凍結、バーン、Token-2022 手数料の引き出し、ホルダースナップショットの書き出し、リスクスキャン。 [トークンコンソール](https://sol.gtokentool.com/Token/management?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-console) · [ホルダースナップショット](https://sol.gtokentool.com/Token/Snapshot?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-snapshot) · [リスクスキャン](https://sol.gtokentool.com/Token/audit?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-audit)
- **流動性とロック** — プール作成、流動性の削除・一括削除、LP バーン、トークンまたは LP のロック。解除時刻はオンチェーンで確認できます。 [プール作成](https://sol.gtokentool.com/liquidityManagement/CreatePool?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-create-pool) · [流動性削除](https://sol.gtokentool.com/liquidityManagement/remove?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-remove-liquidity) · [トークンロック](https://sol.gtokentool.com/locks/createLock?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-lock)
- **一括送金** — 複数ウォレットへの送金、ウォレット間の一括送金、多数から 1 つへの集約、ウォレットの一括生成、新ウォレットへの資産移行。 [一括送金](https://sol.gtokentool.com/batchTool/batchTransfer?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-batch-transfer) · [集約](https://sol.gtokentool.com/batchTool/gather?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-sweep) · [ウォレット一括生成](https://sol.gtokentool.com/walletManagement/batchCreateWallet?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-batch-wallets) · [資産移行](https://sol.gtokentool.com/walletManagement/migrateAssets?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-migrate-assets)
- **プレセール** — 専用ページ付きの IDO を開始。購入者はページから参加し、終了後にトークンを受け取ります。 [IDO](https://sol.gtokentool.com/ido?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-ido)
- **配布ツール** — 指定ウォレットへトークンを送るターゲット買い、アドレスの自動フリーズとクイックフリーズ、対象トークンの買いを追いかけて設定ルールで売るコピーセル bot。 [ターゲット買い](https://sol.gtokentool.com/market/buyToDesignatedAddress?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-target-buy) · [自動フリーズ](https://sol.gtokentool.com/market/autoFreeze?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-auto-freeze) · [コピーセル bot](https://sol.gtokentool.com/market/followUpSell?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-copy-sell)
- **出来高ツール** — Raydium、Pump.fun、Jup、Letsbonk の出来高 bot。サンドイッチ対策の出来高、自動売却、マルチスレッド売りも利用できます。 [出来高 bot](https://sol.gtokentool.com/market/jupMarket?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-volume)
- **Pump と Letsbonk** — バンドル発行＋購入、ワンクリック売買、新規アドレス購入、マイクロトレード、移行＋購入。 [バンドル発行](https://sol.gtokentool.com/pump/bundle?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-pump-bundle) · [購入](https://sol.gtokentool.com/pump/pumpBuy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-pump-buy) · [売却](https://sol.gtokentool.com/pump/pumpSell?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-pump-sell) · [移行＋購入](https://sol.gtokentool.com/pump/pumpMigrationAndBuy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sol-pump-migrate)

### EVM ネットワーク — 13 チェーン

- **トークン作成** — 標準、税制、ホルダー還元、複利、ERC-314 の各タイプ。タイプごとに専用の入力フォームがあり、署名前に手数料が表示されます。 [トークン作成](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=token-creator)
- **流動性** — 同じトランザクションでの初回購入付きプール作成、主要 V2/V3 DEX での追加・削除、ステーブルプールでのステーブルコイン交換。 [プール作成](https://www.gtokentool.com/ja/createLiquidityAndBuy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=liquidity-first-buy) · [流動性削除](https://www.gtokentool.com/ja/addliquidity?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=add-remove-liquidity) · [ステーブルコイン交換](https://www.gtokentool.com/ja/stableSwap?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=stablecoin-swap)
- **ロック** — 自分のトークンまたは LP をロック。解除時刻はオンチェーンに記録され、誰でも検証できます。 [トークンロック](https://www.gtokentool.com/ja/tokenlock?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=token-lock) · [LP ロック](https://www.gtokentool.com/ja/lplock?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=lp-lock)
- **一括送金** — CSV インポートで数百ウォレットへ一括送金、NFT の一括送信、複数ウォレットによる同一ブロック購入（バンドル）。 [一括送金](https://www.gtokentool.com/ja/sendertoken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=multisender) · [NFT 一括送信](https://www.gtokentool.com/ja/sendernft?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=batch-nfts) · [同一ブロックバンドル](https://www.gtokentool.com/ja/bundle?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=same-block-bundle)
- **トークン管理** — 名称・シンボル・SNS 情報の編集、ミント/フリーズ権限の放棄、ホルダースナップショットの書き出し、送金ごとにホルダーを自動で増やす機能。 [トークンコンソール](https://www.gtokentool.com/ja/managetokens?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=token-console) · [ホルダースナップショット](https://www.gtokentool.com/ja/fwlist?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=holder-snapshot) · [ホルダー増加](https://www.gtokentool.com/ja/increaseAddr?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=grow-holders)
- **プレセールとステーキング** — 専用ページと進捗バー付きの IDO、プレセール一覧、ステーキングプールと NFT ステーキング。 [IDO](https://www.gtokentool.com/ja/idov2?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ido) · [IDO 一覧](https://www.gtokentool.com/ja/idov2/list?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ido-list) · [ステーキング](https://www.gtokentool.com/ja/mining?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=staking) · [NFT ステーキング](https://www.gtokentool.com/ja/pledgeNFT?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=nft-staking)
- **トレードツール** — スケジュールで約定する出来高 bot、対象ウォレットを追うコピートレード、BNB Chain 上の Flap / Four 内盤発行。 [出来高 bot](https://www.gtokentool.com/ja/bot?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=volume-bots) · [Flap](https://www.gtokentool.com/ja/flap?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=flap) · [Four](https://www.gtokentool.com/ja/FourSell?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=four)
- **NFT とインスクリプション** — NFT コレクションのデプロイ、一括ミント、オンチェーンインスクリプション。 [NFT 作成](https://www.gtokentool.com/ja/nft?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=nft-creator) · [インスクリプション](https://www.gtokentool.com/ja/createInscription?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=inscriptions)

### Sui

- **トークン作成** — Sui コインの作成、追加発行、名称・シンボル・アイコンの更新、バーン、アドレスのブロックと解除。 [トークン作成](https://sui.gtokentool.com/ja/Token/createToken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-create) · [追加発行](https://sui.gtokentool.com/ja/Token/mint?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-mint) · [バーン](https://sui.gtokentool.com/ja/Token/burn?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-burn) · [アドレスブロック](https://sui.gtokentool.com/ja/Token/block?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-block)
- **流動性** — Cetus でのプール作成、流動性の追加、削除。 [プール作成](https://sui.gtokentool.com/ja/LiquidityManagement/createPool?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-create-pool) · [流動性追加](https://sui.gtokentool.com/ja/LiquidityManagement/addLiquidity?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-add-liquidity) · [流動性削除](https://sui.gtokentool.com/ja/LiquidityManagement/removeLiquidity?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-remove-liquidity)
- **一括送金** — 一括送金、多対一の集約、リレー送金、ウォレットの一括生成。 [一括送金](https://sui.gtokentool.com/ja/batchTool/batchTransfer/Token?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-batch-transfer) · [集約](https://sui.gtokentool.com/ja/batchTool/batchTransfer/manyToOne?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-sweep) · [リレー送金](https://sui.gtokentool.com/ja/batchTool/batchTransfer/relay?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-relay) · [ウォレット一括生成](https://sui.gtokentool.com/ja/walletManagement/batchCreateWallet?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-batch-wallets)
- **出来高 bot** — 選択したウォレットから一定間隔で売買します。 [出来高 bot](https://sui.gtokentool.com/ja/market?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=sui-volume)

### Tron

- **トークン作成** — TRC-20 トークンを作成し、ソースコードを公開して保有者が検証できるようにします。 [トークン作成](https://tron.gtokentool.com/ja/createToken?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-create)
- **一括送金** — 一括送金と、複数ウォレットから 1 つへの集約。 [一括送金](https://tron.gtokentool.com/ja/batchSender?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-batch-send) · [集約](https://tron.gtokentool.com/ja/collect?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-collect)
- **ウォレットと手数料** — ウォレットの一括生成と、エネルギー租用。TRX を直接支払うより送金コストを抑えられます。 [ウォレット一括生成](https://tron.gtokentool.com/ja/wallet?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-wallets) · [エネルギー租用](https://tron.gtokentool.com/ja/energy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=tron-energy)

### TON

- **トークン作成** — Jetton を作成し、その後も管理できます。 [トークン作成](https://ton.gtokentool.com/ja/create?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-create) · [トークンコンソール](https://ton.gtokentool.com/ja/management?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-console)
- **一括送金** — 一括送金、ウォレットの一括生成、多ウォレットからの集約。 [一括送金](https://ton.gtokentool.com/ja/send?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-multisender) · [ウォレット一括生成](https://ton.gtokentool.com/ja/send?tab=2&utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-batch-wallets) · [集約](https://ton.gtokentool.com/ja/collection?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-sweeper)
- **流動性** — STON.fi でのプール作成、流動性の追加・削除、LP バーン。 [プール作成](https://ton.gtokentool.com/ja/fluidity/create?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-create-pool) · [流動性追加](https://ton.gtokentool.com/ja/fluidity/add?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-add-liquidity) · [流動性削除](https://ton.gtokentool.com/ja/fluidity/remove?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-remove-liquidity) · [LP バーン](https://ton.gtokentool.com/ja/fluidity/burn?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=ton-burn-lp)

## はじめ方

1. **ウォレットを接続** — MetaMask、OKX Wallet、TokenPocket、またはモバイルウォレットのブラウザ
2. **チェーンとトークンの種類を選択** — 標準、税制、ホルダー還元、複利など
3. **パラメータを入力してデプロイ** — 署名前に手数料を確認。デプロイ失敗時は課金されません

## 手数料

プラットフォーム手数料は「チェーン × テンプレート」ごとに発行ページで表示され、ウォレット接続前と署名前に確認できます。ネットワーク手数料は別途かかります。一括送金・ロック・出来高ツールの規則は[手数料ガイド](https://docs.gtokentool.com/fu-wu-fei-yong?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=fees)にまとめています。

## よくある質問

**BSC でトークンを発行するには？**

ウォレットを接続し、BSC とテンプレートを選び、名前と供給量を入力してウォレットで確認します。他の EVM チェーンも同じ流れ、Solana などは各サイトで操作します。[トークンを発行](https://www.gtokentool.com/ja/tokenfactory?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=faq-launch)

**発行費用はいくらですか？**

プラットフォーム手数料はチェーンとテンプレートごとに発行ページに表示され、ネットワーク手数料は別途かかります。

**発行後に流動性を追加して取引を始めるには？**

デプロイ後にプール作成ツールを開き、自分のトークンと BNB や USDT などのクォート通貨を選び、初回購入と流動性を同時に追加します。作成後すぐ DEX で取引できます。[プールを作成](https://www.gtokentool.com/ja/createLiquidityAndBuy?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=faq-pool)

**発行後に名前やアイコンを変更できますか？**

はい。名前・シンボル・アイコンはトークンコンソールで変更できます。税率や分配は多くのテンプレートでデプロイ時に確定します。

**トークンや LP をロックするには？**

ロックツールでトークンまたは LP を選び、解除時刻を設定して確認します。解除時刻はオンチェーンで確認できます。[ロックツール](https://www.gtokentool.com/ja/tokenlock?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=faq-lock)

**コントラクトのソースはどこにありますか？**

[contract リポジトリ](https://github.com/GTokenTool/GTokenTool-Contract) で Solidity を公開しています。

## ドキュメント

- [使い方ガイド](https://docs.gtokentool.com/?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=docs) — ツールごとの手順
- [コントラクトソース](https://github.com/GTokenTool/GTokenTool-Contract) — プラットフォームで使用中の Solidity コントラクト
- [AI Skills](https://github.com/GTokenTool/GTokenTool-AI-Skills) — Binance Agentic Wallet 向け agent skills

## セキュリティ

- コントラクトは社内レビュー済みです。第三者監査レポートは提供しておらず、公開ソースが最終的な判断基準です。
- 脆弱性は [SECURITY.md](../../SECURITY.md) の非公開窓口から報告してください。公開 Issue に秘密鍵・シードフレーズ・API キーを貼らないでください。

## コミュニティ

[Telegram（中国語）](https://t.me/gtokentool?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=community-telegram-cn) · [Telegram（英語）](https://t.me/GToken_EN?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=community-telegram-en) · [X](https://x.com/gtokentool?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=community-x) · [YouTube](https://www.youtube.com/@GTokenTool?utm_source=github&utm_medium=repo&utm_campaign=main_readme&utm_content=community-youtube)

---

<p align="center">
  <sub>本内容は情報提供のみを目的としており、投資助言ではありません。トークンの発行・取引にはリスクが伴います。</sub>
</p>
