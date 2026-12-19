# DEX Tabs (Web)

現物の取引量が多いDEXをまとめて開けるランチャーです。Bitget Wallet の Dapps ブラウザで開くと、各DEXでウォレットをそのまま接続できます。

- タップすると、そのDEXに移動します（同じブラウザ内の通常の移動なので、ウォレットの接続がそのまま使えます）。
- 「編集」で並び替え（↑↓）・削除・追加・初期化ができます。設定はその端末のブラウザ内（localStorage）だけに保存され、どこにも送信されません。
- 追加できるのは https のURLだけです。

## 初期のDEX
Jupiter / Raydium / Meteora / Orca（Solana）、Uniswap / PancakeSwap / Aerodrome / KyberSwap / 1inch（EVM）

## 構成
外部ライブラリなしの静的ページです（`index.html` 1枚）。GitHub Pages でそのまま配信しています。
