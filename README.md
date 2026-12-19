# DEX Tabs (Web)

現物の取引量が多いDEXをまとめて開けるランチャーです。Bitget Wallet の Dapps ブラウザで開くと、各DEXでウォレットをそのまま接続できます。

- タップすると、そのDEXに移動します（同じブラウザ内の通常の移動なので、ウォレットの接続がそのまま使えます）。
- 「編集」で並び替え（↑↓）・削除・追加・初期化ができます。設定はその端末のブラウザ内（localStorage）だけに保存され、どこにも送信されません。
- 追加できるのは https のURLだけです。
- 右上のメニューで言語を切り替えられます（English / 日本語 / 简体中文 / 繁體中文 / 한국어 / Tiếng Việt / Bahasa Indonesia / Türkçe / Русский / Español）。最初は端末の言語に合わせ、なければ英語になります。文言は `i18n.js` にあります。

## 初期のDEX
Jupiter / Raydium / Meteora / Orca（Solana）、Uniswap / PancakeSwap / Aerodrome / KyberSwap / 1inch（EVM）

## 構成
外部ライブラリなしの静的ページです（`index.html` 1枚）。GitHub Pages でそのまま配信しています。
