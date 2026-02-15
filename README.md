# Claude Code Estimate Skill

Google Spreadsheet に見積書を自動生成する [Claude Code](https://claude.com/claude-code) スキルです。

議事録・要件・口頭メモなどの入力から、統一テンプレートで見積書を作成します。

## 生成される見積書

| 列 | 内容 |
|----|------|
| 大項目 | セクション名（必須機能/マスタ管理画面/ユーザー側画面/その他/任意機能） |
| 中項目 | 機能グループ名 + SUM数式で小計自動算出 |
| 小項目 | 個別機能名・説明・金額 |
| 御見積（税抜） | `¥#,##0` フォーマット、SUM数式で自動集計 |
| マスタ/ユーザー | 管理画面・ユーザー側の対応フラグ |
| 減少可能項目 | 削減交渉可能な機能のフラグ |

デザイン（ヘッダー色・列幅・固定行列・フィルター等）も自動適用されます。

## インストール

```bash
git clone https://github.com/mrt168/claude-code-estimate-skill.git ~/.claude/skills/estimate
```

## 前提条件

- [Claude Code](https://claude.com/claude-code) がインストール済み
- [gog CLI](https://github.com/mrt168/gog) がインストール・認証済み（Google Sheets 操作用）
- Python 3 + `google-api-python-client`, `google-auth` がインストール済み（シート設定用）

## 使い方

Claude Code 内で以下を実行:

```
/estimate <内容>
```

### 入力例

```
/estimate BUTAI様の追加開発。動画シリーズ機能と通知機能が欲しい
```

```
/estimate
- クリニック予約管理システム
- 患者管理、予約管理、医師管理が必要
- 患者側のマイページと予約画面も
```

```
/estimate <議事録テキストを貼り付け>
```

## 仕組み

1. **入力解析** - 案件名・アクター・必要機能・規模感を特定
2. **データ作成** - `gog sheets` でスプレッドシート作成・データ書き込み
3. **数式設定** - 中項目行に SUM 数式、合計行に総額数式を設定
4. **デザイン適用** - 色・列幅・固定行列・フィルター・通貨フォーマットを適用
5. **URL提示** - 完成したスプレッドシートの URL を返却

## カスタマイズ

`SKILL.md` 内の金額テーブルやセクション構造を編集することで、自社の単価やテンプレートに合わせられます。

## License

MIT
