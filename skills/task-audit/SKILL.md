---
name: task-audit
description: アクティブタスクの不備（due 未設定、見積もり未設定、ステータス不整合など）を検出し、ユーザー承認のもと修正する。
metadata:
  short-description: タスクメタデータの棚卸し
  trigger: daily-review からの内部呼び出し（light モード）
  connectors:
    - Notion
  internal-skills: []
---

# Task Audit

タスクのメタデータを整理し、計画の信頼性を維持する内部スキル。

Level 1 では `daily-review` から `light` モードで呼ばれる。`full` モードは Lv.2 以降（weekly-plan 用）。

---

## 入力

呼び出し元が以下を渡す：

- `resolved_databases`: config-load の出力（呼び出し元が取得済み）
- `mode`: `light`（daily-review 用）| `full`（Lv.2 以降、weekly-plan 用）
- オプション: `project_filter`

## Step 1: 問題のあるタスクをクエリ

### light モード（daily-review 用）

```
Tasks DB: status in ("todo", "doing", "waiting") AND (due is empty OR estimate is empty)
```

### full モード（Lv.2 以降）

以下すべてのクエリを実行：

**due 未設定:**
```
Tasks DB: status in ("todo", "doing", "waiting") AND due is empty
```

**見積もり未設定:**
```
Tasks DB: status in ("todo", "doing", "waiting") AND estimate is empty
```

**見積もり5h超:**
```
Tasks DB: status in ("todo", "doing", "waiting") AND estimate > 5
```

**stale doing（7日以上 doing のまま）:**
```
Tasks DB: status = "doing" AND Started <= today - 7日
```

`Started` プロパティが存在しない場合、このチェックはスキップする。

**waiting 理由不明:**
```
Tasks DB: status = "waiting"
→ 各タスクページ本文を確認し、「## 待ち状態」セクションがないものを抽出
```

## Step 2: 問題をテーブルで提示

```
【タスクメタデータの問題】 N件

| # | タスク | プロジェクト | 問題 | 現在の値 |
|---|--------|-------------|------|---------|
| 1 | タスクE | PJ-X | due 未設定 | — |
| 2 | タスクF | PJ-Y | 見積もり未設定 | — |
| 3 | タスクG | PJ-X | 見積もり 8h（分割検討） | 8h |
| 4 | タスクH | PJ-Z | doing 10日間（stale?） | doing since 05-12 |
| 5 | タスクI | PJ-X | waiting 理由不明 | waiting |

修正しますか？（番号で選択 / 「全部」/ 「後で」）
```

0件なら「問題のあるタスクはありません」を返して終了。

## Step 3: 修正を適用

ユーザーの回答に基づいて処理する：

- **due 未設定** → due を質問して設定
- **見積もり未設定** → 見積もりを質問して設定（`0.25, 0.5, 1, 2, 3, 5, 8, 13` のいずれか）
- **見積もり5h超** → 「分割しますか？」と確認。分割する場合はサブタスク案を提示。
- **stale doing** → 「まだ作業中？waiting に変更？closed？」と確認
- **waiting 理由不明** → 理由を質問し、タスクページ本文に `## 待ち状態 (YYYY-MM-DD)` を追記

各修正は1件ずつ確認ではなく、テーブルでまとめて回答できるようにする：

```
以下の設定でよいですか？

| # | タスク | due | 見積もり |
|---|--------|-----|---------|
| 1 | タスクE | 来週金曜 | — |
| 2 | タスクF | — | 2h |
```

**プロパティの存在チェック:**
- `Started` / `Completed` / `Spent` プロパティがスキーマに存在しない場合は該当更新をスキップする。エラーにしない。

## Step 4: サマリーを返す

```yaml
audit_results:
  checked: 15
  issues_found: 5
  fixed: 3
  skipped: 2
  remaining_issues:
    - "タスクG: 見積もり 8h、分割保留"
    - "タスクI: waiting 理由を後で確認"
```

---

## ガードレール

- リストが長い場合（10件超）、1回ですべて解決することを強制しない。「残りは次回」でOK。
- due、見積もり、ステータスの変更は事前にテーブルで提示して確認する。
- light モードでは due/estimate 未設定のみチェックし、stale doing や waiting 理由は確認しない。
- `Started` / `Completed` / `Spent` プロパティが存在しない場合はスキップする（エラーにしない）。
- 待ち状態の理由はタスクページ本文に `## 待ち状態 (YYYY-MM-DD)` として追記する。既存の待ち状態セクションは上書きしない。
