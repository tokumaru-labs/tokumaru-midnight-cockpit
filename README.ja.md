[English](README.md) | 日本語

# Tokumaru Midnight Cockpit

**Publisher:** Tokumaru Labs

**License:** GPL-3.0-only for the source files (`manifest.json`, `README.md`)。詳細は [LICENSE](./LICENSE) および [TRADEMARKS.md](./TRADEMARKS.md) を参照してください。

![夜の滑走路と、テーマを適用したChromeの濃紺のフレームと青いタブ](store/ja/01-night-approach.png)

[標準テーマとの配色比較](store/ja/02-theme-comparison.png)

## テーマを入手する

| 配布先 | バージョン | 導入方法 |
| --- | --- | --- |
| [Chrome ウェブストア](https://chromewebstore.google.com/detail/tokumaru-midnight-cockpit/beojajgnobiaklkccnjlnpndbdcbebke) | v0.1.2 · 2027年1月1日更新 | パソコンでストアを開き、「Chrome に追加」を選びます。 |
| [GitHub Releases](https://github.com/tokumaru-labs/tokumaru-midnight-cockpit/releases/tag/v0.1.1) | v0.1.1 | ZIPを展開し、下の手順に従ってChromeに読み込みます。 |

明るい配色が好みなら、[Tokumaru Daylight Stillwater - Mist](https://chromewebstore.google.com/detail/tokumaru-daylight-stillwa/nhmedpgoaajadlkaeaicadpoigmadgno) もあります。少し藤色を重ねた青いタブと、淡い空色の新しいタブが特徴です。

以下の配色表と手動インストール手順は、このリポジトリのファイルに対応しています。

## コンセプト

Tokumaru Midnight Cockpit は、Tokumaru Labs の秘密基地・コックピットをイメージした Chrome テーマです。深いネイビーとチャコールを基調に、選択中のタブだけ落ち着いたシアン〜ブルーのアクセントを効かせています。派手なゲーミングRGB調にはせず、長時間の使用でも目が疲れにくい、落ち着いたトーンを目指しました。非選択タブは暗めに沈めつつ、文字は視認性を保っています。

Classic は `theme.colors`、`theme.tints`、`theme.properties` でブラウザの配色を設定します。滑走路のビジュアルはアイコンとストアの紹介画像に使っています。JavaScript・HTML・権限は一切含まれていません。

## 安全性・プライバシーについて

- **JavaScriptなし** — スクリプトは一切含まれていません。
- **HTMLなし** — HTMLファイルは含まれていません。
- **権限なし** — 拡張機能のマニフェストは権限を一切要求しません。
- **外部通信なし** — 外部への通信は行いません。
- **追跡なし** — データの収集・計測・送信は一切行いません。

## 主要配色

| 用途 | キー | HEX | RGB |
|---|---|---|---|
| ウィンドウフレーム(非選択タブ側の地色) | `frame` | #08131D | 8, 19, 29 |
| 非アクティブウィンドウのフレーム | `frame_inactive` | #060E16 | 6, 14, 22 |
| ツールバー / 選択中タブのアクセント | `toolbar` | #1D465A | 29, 70, 90 |
| 選択中タブの文字色 | `tab_text` | #F4FCFF | 244, 252, 255 |
| 非選択タブの文字色 | `tab_background_text` | #7890A5 | 120, 144, 165 |
| ブックマークバーの文字色 | `bookmark_text` | #D8E5ED | 216, 229, 237 |
| 新しいタブページの背景 | `ntp_background` | #10181F | 16, 24, 31 |
| 新しいタブページの文字色 | `ntp_text` | #DCE3EA | 220, 227, 234 |
| 新しいタブページのリンク色 | `ntp_link` | #5FA8C9 | 95, 168, 201 |
| 新しいタブページのヘッダー | `ntp_header` | #1B2A38 | 27, 42, 56 |

### tints(補助的な色調整)

- `buttons`: `[0.56, 0.18, 0.55]` — ツールバーのボタンアイコンに、アクセントと同系統のごく淡いブルーの色味を加える。彩度(2項目め)は 0.18 に抑え、ゲーミングRGB的な派手さを避けている。
- `background_tab`: `[-1, -1, -1]` — Chrome標準の自動色調整を無効化し、`frame` で指定した色をそのまま非選択タブに適用する(意図した読みやすさ・暗さのバランスを保つため)。

## Chromeでの手動インストール方法(Windows)

手元に保存したリポジトリからインストールする場合は、以下の手順で読み込みます。

1. Chrome を開き、アドレスバーに `chrome://extensions` と入力して Enter。
2. 画面右上の「デベロッパーモード」トグルを ON にする。
3. 左上の「パッケージ化されていない拡張機能を読み込む」をクリック。
4. フォルダ選択ダイアログで本フォルダ(`tokumaru-midnight-cockpit`)を選択する。
5. 拡張機能一覧に「Tokumaru Midnight Cockpit」が追加され、Chrome のウィンドウ全体の配色が変わることを確認する。
6. 別のテーマに戻したい場合は、`chrome://extensions` で本テーマを「削除」するか、`chrome://settings/manageProfile` からテーマをリセットする。

## GitHub版の更新履歴

- **v0.1.1** で夜の滑走路のアイコンと、日本語・英語のストア紹介画像を追加しました。
- **v0.1.0** で Classic 版の配色を公開しました。
- 将来的に背景画像入りのバリエーションを追加する場合は、本フォルダ直下に `images/` を新設し、`manifest.json` の `theme.images` セクションで参照する想定です。

## ライセンスとブランド表記

- ソースファイル(`manifest.json`, `README.md`)は GPL-3.0-only の下で公開されています。詳細は [LICENSE](./LICENSE) を参照してください。
- [滑走路のアイコン原画](store/night-approach.png)と日英の紹介画像は `store/` に収録しています。
- 「Tokumaru Labs」および「Tokumaru Midnight Cockpit」というブランド名・テーマ名の扱いについては、ライセンス許諾とは別に [TRADEMARKS.md](./TRADEMARKS.md) を参照してください。

## 不具合報告・フィードバック

不具合や改善のご提案は [GitHub Issues](https://github.com/tokumaru-labs/tokumaru-midnight-cockpit/issues) までお願いします。

---

Tokumaru Midnight Cockpit は **Tokumaru Labs** が開発・保守しています。
