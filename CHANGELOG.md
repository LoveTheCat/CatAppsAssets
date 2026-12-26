# Changelog

## 2026-12-27 — FcgExtension：患者マスターの分類・ヘルプ（FcgExtension#328）
- `data/fcgextension/patient-groups.json` を足した（患者の一覧のくくりと状態の名前・順番・判定の月数）。FcgEx v0.141.0 から自動で読む。
- `help.json`：マスター管理の新しい一覧の説明。

## 2026-12-26 — FcgExtension ヘルプ第37版（FcgExtension#325）
- `help.json`：マスター管理の訪問の状態の意味を、請求で決めた言葉に直した。

## 2026-12-26 — FcgExtension ヘルプ第36版・エラーの番号第12版（FcgExtension#325）
- `help.json`：マスター管理の「一時休止」・再開・自動で継続中に戻る決まり（v0.140.0から）の説明を足した。前の版の拡張には今までの説明が出る。
- `error-messages.json`：E905・E906を足した。前からある番号と語は変えていない。

## 2026-12-26 — FcgExtension ヘルプ第34版（FcgExtension#319）
- `help.json`：［FAXの送付の記録］の場所を「居宅計画書を送る」の欄に直した（v0.138.1から）。前の版の拡張には今までの説明が出る。

## 2026-12-26 — 入口ページのアプリ名（CatWidgets#2）
- `html/launch/`：アイコンの一覧の CatWidgets を CatPortal にした。ほかは変えていない。

## 2026-12-26 — CatPortalのアイコン（CatWidgets#2）
- CatWidgetsをCatPortalに改名するため、同じ図案を `images/favicons/CatPortal.*` と `images/icons/CatPortal/` に置いた。CatWidgetsの分は残す。

## 2026-12-25 — FcgExtension ヘルプ第33版・エラーの番号第11版・ミニランチャーの並び（FcgExtension#313・#314・#315）
- `help.json`：v0.138.0 のボタン名と、時間のかかる作業の順番待ち・ミニランチャーの説明を足した。前の版の拡張には今までの説明が出る。
- `error-messages.json`：E904（ミニランチャーの設定を保存できない）と、順番待ちの文を足した。前からある番号と語は変えていない。
- `office-link.json`：ミニランチャーの並びを FcgPortal・FcgOffice・デジカル・MCS・カイポケ にした。形は同じなので、前の版でも読める。

## 2026-12-25 — FcgExtension ヘルプ第32版・エラーの番号第10版（FcgExtension#312・#309）
- `help.json`：マスター管理の「点検・取り込み」・書類が必要な患者の抽出・デジカルから出す医師（v0.137.0から）の説明を足した。前の版の拡張には今までの説明が出る。
- `error-messages.json`：E111（施設管理の権限がない）・E408（実績が確定していない月）を足した。前からある番号は変えていない。

## 2026-12-25 — FcgExtension ヘルプ第31版・通信の設定第3版（FcgExtension#310）
- `help.json`：マスター管理が患者起点になった（v0.136.0から）説明を足した。前の版の拡張には今までの説明が出る。
- `digikar-tuning.json`：指示書の算定とみなす名前 `orderFees` を足した。前の版は読まない。通信の間隔は変えていない。

## 2026-12-25 — FcgExtension ヘルプ第25版（FcgExtension#297）
- `data/fcgextension/help.json`：「カイポケの実績を入れる」に、v0.132.0から出る［未確定に戻す］・実績の状態・確定済みの扱いを足した。前の版の拡張には今までの説明が出る。

## 2026-12-24 — ファビコンの配色を用途とアプリで見分けられるようにした
- 22アプリの `images/favicons/` と `images/icons/` を差し替えた。個人用は色の地、クリニック用は白い地、裏方は紺。CatCardの絵は名刺から表に変えた。ファイル名とURLは同じ（#40）。

## 2026-12-24 — FcgExtension チェスト算定確認のルール第3版・ヘルプ第21版・エラーの番号第7版
- チェストの算定確認書は、書類に載っている人のカルテだけを調べる形になった（FcgExtension v0.126.0、FcgExtension#284）。ルールの文を直し、E413をなくしてE416を足した。前の版でも読める。

## 2026-12-24 — FcgExtension チェスト算定確認のルール第2版・ヘルプ第20版
- `chest-rules.json` 第2版：睡眠検査の機種ごとの決まり（アプノ8・スリーププロファイラー）と、要確認の文を足した。機種ごとの決まりは FcgExtension v0.125.0 から使う。前の版でも読める（FcgExtension#280）。
- ヘルプ：月次点検の3段の並びと新しいボタン名（v0.125.0から出る。FcgExtension#279）。

## 2026-12-24 — FcgExtension チェスト算定確認のルール第1版・ヘルプ第19版
- `data/fcgextension/chest-rules.json` を足した。「チェスト算定確認」の判定の語句と、要確認の文。FcgExtension v0.124.0 から読む（FcgExtension#276）。

## 2026-12-24 — 点検の関係（FcgOffice・FcgEx）第2版の配信
- `data/shared/check-relations.json` 第2版：FcgOffice v0.66.0 で足した点検に合わせた。FcgExだけだった7つが「同じ」になり、請求もれなど3つを「FcgOfficeだけ」に足した（FcgOffice#63）。

## 2026-12-24 FcgExtension：ヘルプ第18版・エラーの番号第6版
- ヘルプに「チェスト算定確認」（H106。FcgExtension v0.123.0から出る）、エラーの番号に E411〜E415 を足した（FcgExtension#272）。

## 2026-12-24 — FcgExtension 業務フロー 第4版の配信
- `flow.json` 第4版：レセプト点検の順番を「FcgEx → マイティーチェッカー → FcgOffice」に変えた。FcgOfficeを提出前の最後の確認にする（本人決定、FcgOffice#63）。

## 2026-12-24 — 点検の関係（FcgOffice・FcgEx）第1版の配信
- `data/shared/check-relations.json` を足した。FcgOfficeの月次点検とFcgExの点検を「同じ・FcgOfficeだけ・FcgExだけ」に分けた一覧で、FcgOffice v0.65.0 が読む（FcgOffice#60）。FcgExは後で読む予定（FcgExtension#271）。

## 2026-12-24 — FcgExtension ヘルプ 第17版の配信
- `help.json` 第17版：受付タブの「お渡し書類の準備」の題名を「外来お渡し書類の準備」に変えた（FcgExtension#269、v0.121.1）。

## 2026-12-24 — 入口ページ v0.2.1（追加手順の文言）
- 「ホーム画面に追加」の手順を、共有ボタンが「≡」の中にあるiOS 27のSafariに合わせた。

## 2026-12-24 — FcgExtension v0.121.0 の配信（点検ルール 第16版・ヘルプ 第16版・月次点検の文言 第4版）
- `recept-rules.json` 第16版：加算ごとの決まりを足した（FcgExtension#257）。v0.120.0以前のFcgExは、新しい形のルールを飛ばし、R321・R406・R602・R603・R705だけを使う。
- `help.json` 第16版・`check-messages.json` 第4版：上の説明を足した。

## 2026-12-24 — FcgExtension 点検ルール 第15版・ヘルプ 第15版・月次点検の文言 第3版の配信
- `recept-rules.json` 第15版：在宅精神療法の「カルテに診療時間（○分）がない」（R802）と「介護度を確認」（R805）を外した。R805は一旦外したもので、戻すときは第14版の `careLevel` を足す。ほかの指摘は変えていない。拡張の更新は不要（FcgExtension#265）。
- `help.json` 第15版・`check-messages.json` 第3版：上の2つの説明を外した。

## 2026-12-23 — FcgExtension 点検ルール 第10版・ヘルプ 第9版・業務フロー 第3版の配信
- `recept-rules.json` 第10版：指摘ごとに「確認だけ」の印（`level`）を付け、新しい形のルールの置き場（`extraRules`、今は空）を足した。点検の条件は変えていない。前の版のFcgExは、どちらも読み飛ばす（FcgExtension#252・#255）。
- `help.json` 第9版：即時・日次・月次点検の説明を v0.116.0 に合わせた。前の版には、前の説明が出る。
- `flow.json` 第3版：レセプト点検に「提出の直前に、FcgExの月次点検で全員をもう一度確かめる」を足した。

## 2026-12-23 — FcgExtension ヘルプ 第8版の配信
- `help.json` 第8版：居宅計画書のFAX（H303）を、v0.115.0 の［FAX(β)］に合わせた。まだ本番には送れないこと、居宅マスターにいない患者の足し方、試し送りは控えも記録も残らないことを書いた（FcgExtension#171）。

## 2026-12-23 — FcgExtension エラー文 第5版の配信
- `error-messages.json` 第5版：E407「介護の実績の確定もれがある」を追加。E405を「介護の実績が確定しているかを確かめられない」に変えた（v0.114.0で、人数を数えるボタンがなくなったため）。E316・E406に照合の語を追加（FcgExtension#245）。

## 2026-12-23 — FcgExtension エラー文 第4版の配信
- `error-messages.json` 第4版：E512の直し方の「請求表（月次）」を「月次請求表」に変えた。番号と照合の語は変えていない（FcgExtension#242）。

## 2026-12-23 — FcgExtension 業務フロー 第2版の配信
- `flow.json` 第2版：口座振替の「まだ決まっていないこと」の説明が誤っていたので直した。拡張の更新は不要（FcgExtension#234）。

## 2026-12-23 — FcgExtension 業務フロー 第1版の配信
- `flow.json` を新設：「毎月の業務フロー」の画面の内容。v0.110.0 以降の拡張が読む（FcgExtension#234）。

## 2026-12-23 — FcgExtension ヘルプ 第7版の配信
- `help.json` 第7版：居宅計画書のFAX（H303）に、控えのPDFの保存場所とファイル名の説明を追加。拡張の更新は不要（FcgExtension#232）。

## 2026-12-23 — FcgExtension v0.107.0 の配信（点検ルール 第9版・ヘルプ 第5版）
- `recept-rules.json` 第9版：同じ月にどれか1つしか算定できない管理料の条件と文言を追加（R306・R405）。前の版の拡張は、足した項目を読み飛ばす（FcgExtension#223）。
- `help.json` 第5版：v0.107.0 の即時点検・日次点検・月次点検・居宅の説明と、番号の説明を追加。前の版の拡張には、その版の説明が出る。

## 2026-12-23 — FcgExtension v0.106.0 の配信（点検ルール 第8版・ヘルプ・エラーの番号）
- `recept-rules.json` 第8版：自己注射との併算定・電話再診の算定の文言と条件を追加（R304・R305・R404）。前の版の拡張は、足した項目を読み飛ばす（FcgExtension#215・#216）。
- `help.json` 第4版：v0.106.0 の日次点検・月次点検の説明と、番号の説明を追加。前の版の拡張には、その版の説明が出る。
- `error-messages.json` 第2版：文の変更に合わせて、番号を引く語を直した。

## 2026-12-23 — FcgExtension v0.105.0 の配信（エラーの番号・ヘルプ・通信の設定）
- `data/fcgextension/error-messages.json` を追加（第1版）。エラー・お知らせの番号と直し方。FcgExtension v0.105.0 以降が自動で読む。このファイルが正本（FcgExtension#212）。
- `help.json` 第3版：v0.105.0 の日次点検・経営データ・FAXの説明を追加。前の版の拡張には、その版の説明が出る。
- `digikar-tuning.json` 第2版：裏の作業の間隔（bgGapMs）と診療時間外の間隔（nightGapMs・nightFrom・nightTo）を追加。値は今までの間隔と同じ。前の版は読み飛ばす。

## 2026-12-23 — FcgExtensionの点検結果とヘルプに番号、月次点検の文言を配信
- `data/fcgextension/check-messages.json` を追加（第1版）。月次点検の文言。FcgExtension v0.104.0 以降が自動で読む。このファイルが正本（FcgExtension#211・#212）。
- `data/fcgextension/recept-rules.json` 第7版：点検結果の番号（R201〜R403）を足し、文言を短くした。判定の条件は変えていない。前の版の拡張は番号を読み飛ばす。
- `data/fcgextension/help.json` 第2版：番号（H）と「点検結果の番号」の一覧、v0.104.0の月次点検の説明を追加。前の版の拡張には、その版の説明が出る。

## 2026-12-23 — FcgExtensionの点検ルール 第6版（文言の短縮だけ）
- `data/fcgextension/recept-rules.json`：点検結果の文言を「訪問日コメント：なし」のような1行の短い形にした。縦スクロールが増えるため（本人指示）。判定の条件は変えていない。訪問日コメントの日付ごとの文言（カルテなし・訪問でない・読めない・確認できず）も、このファイルから直せるようにした。

## 2026-12-23 — FcgExtensionのヘルプの文章を配信、設定に版の番号
- `data/fcgextension/help.json` を追加。FcgExtension v0.102.0 以降が自動で読む。このファイルが正本。直したら `version` を1つ上げる（FcgExtension#202）。
- `claim-month.json` と `digikar-tuning.json` に `version`（後者は `updatedAt` も）を追加。値は変えていない。前の版の拡張は、足した項目を読み飛ばす（FcgExtension#203）。

## 2026-12-22 — FcgBackofficeのアイコン
- FcgBackofficeのアイコン（SVG原本・64px・32/64/180/192/512px）を追加。

## 2026-12-21 — FcgExtensionの通信設定を配信
- `data/fcgextension/digikar-tuning.json` を追加。FcgExtension v0.49.0 以降が自動で読む。このファイルが正本。

## 2026-12-21 — FcgExtensionの診療月の境目を配信
- `data/fcgextension/claim-month.json`（cutoffDay 10）を追加。FcgExtension v0.48.0 以降が自動で読む。このファイルが正本。

## 2026-12-20 — CatMobileのアイコン、入口ページ v0.2.0
- CatMobileのアイコン（SVG原本・64px・32/64/180/192/512px）を追加。
- 入口ページの対象アプリを、`images/icons/` にある全アプリ（FcgPortal・CatMobile等）に広げた。CatMobileからの「ホーム画面に追加」で使う。

## 2026-12-20 — 入口ページ 試作 v0.1.3
- 埋め込みで開いたとき、アプリの上端が時計・電池の表示の下に潜らないよう、表示を時計の帯の下から始めるようにした。

## 2026-12-20 — 入口ページ 試作 v0.1.2
- URL欄の入力例を削除。アプリ欄は最初「選んでください」にし、未選択では作れないようにした。

## 2026-12-20 — 入口ページ 試作 v0.1.1
- Google Workspaceのドメイン形式のURL（`/a/macros/<domain>/s/…/exec`）を受け付けなかった不具合を修正。

## 2026-12-20 — iPhoneホーム画面用の入口ページ（試作 v0.1.0）
- `html/launch/index.html` を追加。GASアプリをiPhoneのホーム画面からアイコンつき・全画面で開くための入口。GASのURLはページに書かず、URLの#以降にだけ持つ（サーバーへ送られない）。開けるのは `script.google.com` のWeb Appだけ。
- 実機で「そのまま移動」と「埋め込み」のどちらが全画面になるかを確かめるための試作。GitHub Pagesでの配信が前提。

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
