# submil-content

iOS アプリ「サブミル」用の静的コンテンツ配信リポジトリ。

GitHub Pages で公開され、アプリ起動時に取得 + ローカルキャッシュされる。

## 配信URL (Pages 有効化後)

```
https://hikarucode1.github.io/submil-content/services.json
https://hikarucode1.github.io/submil-content/student-plans.json
https://hikarucode1.github.io/submil-content/cancellation-guides.json
```

## 法務ページ (Web 公開)

App Store Connect / アプリ内リンク用に GitHub Pages で公開する。

```
https://hikarucode1.github.io/submil-content/privacy-policy.html   # プライバシーポリシー (#52)
https://hikarucode1.github.io/submil-content/terms.html            # 利用規約 (#53)
https://hikarucode1.github.io/submil-content/support.html          # サポート (App Store 必須 URL, #54)
```

## ファイル

| ファイル | 用途 |
|---|---|
| `services.json` | サブスク追加画面のサジェスト用、主要サービス一覧 |
| `student-plans.json` | 学割プラン情報 + アフィリエイトリンク |
| `cancellation-guides.json` | サービス別の解約手順 |

## 更新ポリシー

- バージョンは `version` フィールドに `YYYY-MM-DD` で記録
- 破壊的変更は version をメジャー上げ (`v2-services.json` 等の別パスにする)
- アフィリリンクが変わったら速やかに更新 (収益直結)

## スキーマ

詳細スキーマは関連プロジェクトの設計ドキュメント参照:
`~/Documents/Obsidian Vault/01-Projects/サブミル/research/05-data-model.md`

## ライセンス

データは個別サービスの公開情報を集約したもの。アプリ「サブミル」専用。
