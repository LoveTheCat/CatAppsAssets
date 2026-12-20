# Changelog

## 2026-12-20 — 全CatAppsのアイコンを複数サイズで整備
- `images/icons/<AppName>/` を新設し、23アプリの 32・64・180・192・512px を追加（ホーム画面・Webアプリ用の180/192/512は角なしの正方形）。
- ファビコンがなかったアプリの図案を新規作成：CatAI・CatBackup・CatCard・CatCastleConsole・CatGASDeploymentManager・CatGPT・CatMemos・CatNote・CatWidgets・FcgCore・FcgRecruit（SVG原本つき）。
- `CatAuth.png` はIDATのCRCが壊れて表示できなかったため、図案を作り直して置き換え（SVG原本つき）。
- `CatRegistry`・`FcgPortal` は64pxは現状のまま、大きいサイズ用に同じ図案のSVGを作成。
- `LoveLog.png` をらぶの写真（2024-03）から作り直し。
- 全PNGを8-bit RGBA・非インターレースで書き出し、signature・全chunkのCRC・IEND・IDAT展開・走査線長・再デコードを検証。

## 2026-12-13 — CatHub favicon
- `images/favicons/CatHub.png`（64×64 RGBA・非インターレース、CRC・IDAT展開・走査線長・再デコードを検証）と元の `CatHub.svg` を追加。ハブ（中心と4つの節点）の図案で、CatHubの配色に合わせた。

## 2026-09-24 — CatAuthClient 1.0.0 / Build 20260924-01
- Added versioned public runtime artifact release tracking for `js/CatAuthClient.js`.
- Artifact is generated from the canonical `LoveTheCat/CatAuth/client/CatAuthClient.js`; do not edit the asset copy directly.
- Client 1.0.0 includes transient claim retry/backoff, popup-close/transaction-timeout handling, and URL-level diagnostic activation.
