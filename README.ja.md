[English](README.md) | 日本語

# Tokumaru Midnight Cockpit

**Publisher:** Tokumaru Labs
**Version:** 0.1.0(Classic — 背景画像なし)
**License:** GPL-3.0-only for the source files (`manifest.json`, `README.md`)。詳細は [LICENSE](./LICENSE) および [TRADEMARKS.md](./TRADEMARKS.md) を参照してください。

## コンセプト

Tokumaru Midnight Cockpit は、Tokumaru Labs の秘密基地・コックピットをイメージした Chrome テーマです。深いネイビーとチャコールを基調に、選択中のタブだけ落ち着いたシアン〜ブルーのアクセントを効かせています。派手なゲーミングRGB調にはせず、長時間の使用でも目が疲れにくい、落ち着いたトーンを目指しました。非選択タブは暗めに沈めつつ、文字は視認性を保っています。

このバージョン(v0.1.0 / Classic)は背景画像を使わず、配色(`theme.colors` / `theme.tints` / `theme.properties`)のみで構成しています。JavaScript・HTML・権限は一切含まれていません。

## 安全性・プライバシーについて

- **JavaScriptなし** — スクリプトは一切含まれていません。
- **HTMLなし** — HTMLファイルは含まれていません。
- **権限なし** — 拡張機能のマニフェストは権限を一切要求しません。
- **外部通信なし** — 外部への通信は行いません。
- **追跡なし** — データの収集・計測・送信は一切行いません。

本テーマは配色のみを定義した `manifest.json` から成る、純粋な Chrome テーマです。

## 主要配色

| 用途 | キー | HEX | RGB |
|---|---|---|---|
| ウィンドウフレーム(非選択タブ側の地色) | `frame` | #0F1720 | 15, 23, 32 |
| 非アクティブウィンドウのフレーム | `frame_inactive` | #0B121A | 11, 18, 26 |
| ツールバー / 選択中タブのアクセント | `toolbar` | #1B3A4B | 27, 58, 75 |
| 選択中タブの文字色 | `tab_text` | #E8EDF2 | 232, 237, 242 |
| 非選択タブの文字色 | `tab_background_text` | #9FB3C8 | 159, 179, 200 |
| ブックマークバーの文字色 | `bookmark_text` | #C7D2DE | 199, 210, 222 |
| 新しいタブページの背景 | `ntp_background` | #10181F | 16, 24, 31 |
| 新しいタブページの文字色 | `ntp_text` | #DCE3EA | 220, 227, 234 |
| 新しいタブページのリンク色 | `ntp_link` | #5FA8C9 | 95, 168, 201 |
| 新しいタブページのヘッダー | `ntp_header` | #1B2A38 | 27, 42, 56 |

### tints(補助的な色調整)

- `buttons`: `[0.56, 0.18, 0.55]` — ツールバーのボタンアイコンに、アクセントと同系統のごく淡いブルーの色味を加える。彩度(2項目め)は 0.18 に抑え、ゲーミングRGB的な派手さを避けている。
- `background_tab`: `[-1, -1, -1]` — Chrome標準の自動色調整を無効化し、`frame` で指定した色をそのまま非選択タブに適用する(意図した読みやすさ・暗さのバランスを保つため)。

## Chromeでの手動インストール方法(Windows)

Chrome Web Store未公開のため、現時点では手動読み込みでのみ利用できます。

1. Chrome を開き、アドレスバーに `chrome://extensions` と入力して Enter。
2. 画面右上の「デベロッパーモード」トグルを ON にする。
3. 左上の「パッケージ化されていない拡張機能を読み込む」をクリック。
4. フォルダ選択ダイアログで本フォルダ(`tokumaru-midnight-cockpit`)を選択する。
5. 拡張機能一覧に「Tokumaru Midnight Cockpit」が追加され、Chrome のウィンドウ全体の配色が変わることを確認する。
6. 別のテーマに戻したい場合は、`chrome://extensions` で本テーマを「削除」するか、`chrome://settings/manageProfile` からテーマをリセットする。

## バージョンについて

- **v0.1.0(本リリース)**: Classic版。背景画像なし、配色のみで構成。
- 将来的に背景画像入りのバリエーションを追加する場合は、本フォルダ直下に `images/` を新設し、`manifest.json` の `theme.images` セクションで参照する想定です。

## ライセンスとブランド表記

- ソースファイル(`manifest.json`, `README.md`)は GPL-3.0-only の下で公開されています。詳細は [LICENSE](./LICENSE) を参照してください。
- 背景画像等のアート素材は本リリース時点では存在しません。
- 「Tokumaru Labs」および「Tokumaru Midnight Cockpit」というブランド名・テーマ名の扱いについては、ライセンス許諾とは別に [TRADEMARKS.md](./TRADEMARKS.md) を参照してください。

## 不具合報告・フィードバック

不具合や改善のご提案は [GitHub Issues](https://github.com/tokumaru-labs/tokumaru-midnight-cockpit/issues) までお願いします。

---

Tokumaru Midnight Cockpit は **Tokumaru Labs** が開発・保守しています。
