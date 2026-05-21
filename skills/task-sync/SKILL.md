---
name: task-sync
description: daily review の内容に基づいてタスクのステータスと実績時間を更新し、引き継ぎメモをタスクページに書く。
metadata:
  short-description: daily review からタスクステータスを同期
  trigger: daily-review からの内部呼び出し
  connectors:
    - Notion
  internal-skills: []
---

# Task Sync

ユーザーが実際に行った作業に基づいてタスクのステータスと実績時間を更新する。`daily-review` の Step 7〜8 で呼ばれる。

---

## 入力

呼び出し元が以下を渡す：

- `review_results`: 各タスクの実績（status, actual_hours, spent_delta, note）
  - `actual_hours`: ユーザーが申告した今日の実績時間
  - `spent_delta`: `Spent` に加算する差分（初回実行なら actual_hours と同値。再実行時は daily-review が算出した差分）
- `active_tasks`: Notion のアクティブタスク一覧
- `daily_page`: 今日の Daily ページ

## Step 1: マッチング

`review_results` の各項目を `active_tasks` と照合する。

- タスク名で完全一致 → マッチ
- タスク名で部分一致 → マッチ候補としてユーザーに確認
- マッチしない → `unmatched_work` に分類（呼び出し元に返す）

## Step 2: 更新候補を提示

```
【ステータス更新の確認】

| # | タスク | 現在 | 変更先 | 実績 | 補足 |
|---|--------|------|--------|------|------|
| 1 | タスクA | doing | done | 2h | 完了日: 今日 |
| 2 | タスクB | todo | doing | 0.5h | 開始日: 今日 |
| 3 | タスクC | doing | waiting | 1h | 理由: レビュー待ち |

この内容でよいですか？（修正があれば番号で指定）
```

## Step 3: 更新を適用

ユーザー確認後、各タスクの Notion ページを更新する。

| 変更先 | プロパティ更新 | ページ本文 |
|--------|--------------|-----------|
| `done` | Status → `done`。`Completed` があれば今日。`Spent` += spent_delta | — |
| `doing` | Status → `doing`。`Started` があり未設定なら今日。`Spent` += spent_delta | — |
| `waiting` | Status → `waiting`。`Spent` += spent_delta | `## 待ち状態 (YYYY-MM-DD)` + 理由を**追記**（既存セクションは上書きしない） |
| `closed` | Status → `closed`。`Completed` があれば今日 | — |

**プロパティの存在チェック:**
- `Started` / `Completed` / `Spent` プロパティがスキーマに存在しない場合は該当更新をスキップする。エラーにしない。

**Spent の冪等更新:**
- `Spent` は累計値。`spent_delta`（呼び出し元が算出した差分）を既存値に加算する。
- `spent_delta` が 0 のタスクは `Spent` を更新しない。
- 二重加算防止の責任は呼び出し元（daily-review）にある。task-sync は渡された `spent_delta` をそのまま適用する。

## Step 4: 引き継ぎメモを書く

`doing` または `waiting` のまま残るタスクについて、引き継ぎメモをドラフトする：

```
【引き継ぎメモ案】

| タスク | メモ |
|--------|------|
| タスクB | 〇〇まで完了。次は△△のレビューから。 |
| タスクC | レビュー待ち。□□さんに依頼済み。 |

この内容でよいですか？（修正があれば指定）
```

確認後、**各タスクの Notion ページ本文**に追記する：

```markdown
## 引き継ぎ (YYYY-MM-DD)

〇〇まで完了。次は△△のレビューから。
```

**既存の引き継ぎセクションは上書きしない。** 新しい日付のセクションをページ末尾に追記する。

## Step 5: 結果を返す

呼び出し元（daily-review）に以下を返す：

```yaml
sync_results:
  updates:
    - url: "https://notion.so/..."
      task: "タスクA"
      old_status: "doing"
      new_status: "done"
      actual_hours: 2
    - url: "https://notion.so/..."
      task: "タスクB"
      old_status: "todo"
      new_status: "doing"
      actual_hours: 0.5
  handoff_notes:
    - url: "https://notion.so/..."
      task: "タスクB"
    - url: "https://notion.so/..."
      task: "タスクC"
  unmatched_work:
    - "緊急バグ対応 (1h)"
  total_actual_hours: 3.5
```

---

## ガードレール

- 「作業した」「見た」などの曖昧な表現だけで `done` にしない。明確に「完了した」と言われた場合のみ。
- ステータス変更は必ずテーブルで提示し、ユーザー確認後に適用する。
- 引き継ぎメモ・待ち状態の既存セクションは絶対に上書きしない。日付付きで追記する。
- `Started` / `Completed` / `Spent` プロパティが存在しない場合はスキップする（エラーにしない）。
- 更新したタスクの URL を結果に含める。
