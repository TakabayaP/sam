---
name: notion-collect
description: 現在のワークフローに必要な Notion コンテキスト（タスク、Daily ページ、プロジェクト、人物、用語）を収集する。
metadata:
  short-description: ワークフロー用の Notion コンテキスト収集
  trigger: 他スキルからの内部呼び出し（直接呼ばない）
  connectors:
    - Notion
  internal-skills:
    - config-load
---

# Notion Collect

他スキルが必要とする Notion コンテキストを収集する内部スキル。読み取り専用。

呼び出し元がモードを指定し、モードに応じて必要なデータだけを取得する。

---

## 入力

呼び出し元が以下を渡す：

- `mode`: `daily-plan` | `daily-review` | `meeting-log` | `meeting-prep` | `ad-hoc`
- `resolved_databases`: config-load の出力
- オプション: `project_filter`, `date_range`, `keywords`

## モード別の収集内容

### daily-plan

| データ | クエリ | 取得内容 |
|--------|-------|---------|
| アクティブタスク | `Tasks DB: status in ("todo", "doing", "waiting")` | name, status, due, estimate, spent, project, url |
| 期限超過タスク | 上記から `due < today` を抽出 | 同上 |
| 期限間近タスク | 上記から `today <= due <= today+3` を抽出 | 同上 |
| doing/waiting タスクのページ本文 | `status in ("doing", "waiting")` の各タスクページを fetch | 最新の `## 引き継ぎ` セクション、最新の `## 待ち状態` セクション |
| 今日の Daily ページ | `Daily DB: Date = today` | 本文全体（既存セクションの有無を確認用） |
| inbox | 今日の Daily ページの `## inbox` セクション | 未処理アイテム一覧 |

**引き継ぎメモの取得先はタスクページの本文**であり、Daily ページではない。daily-review がタスクページに `## 引き継ぎ (YYYY-MM-DD)` を書き込むため、そこから最新のものを読む。

### daily-review

| データ | クエリ | 取得内容 |
|--------|-------|---------|
| 今日の Daily ページ | `Daily DB: Date = today` | 本文全体 |
| 計画タスク | Daily ページの `## 今日の予定` セクションをパース | タスク名と見積もりの一覧 |
| アクティブタスク | `Tasks DB: status in ("todo", "doing", "waiting")` | name, status, due, estimate, spent, project, url |
| 計画タスクのページ本文 | `## 今日の予定` に含まれる各タスクのページを fetch | 現在のページ本文（引き継ぎメモ追記先として必要） |

### meeting-log / meeting-prep

| データ | クエリ | 取得内容 |
|--------|-------|---------|
| アクティブタスク | `Tasks DB: status in ("todo", "doing", "waiting")`。`project_filter` があればフィルター追加 | name, status, due, estimate, project, url |
| 最近完了タスク | `Tasks DB: status = "done" AND Completed >= {date_range_start}` | 同上 |
| 関連 People | `People DB`: `keywords` で検索（参加者名など） | name, role, team, slack_id |
| 関連 Words | `Words DB`: `keywords` で検索 | term, reading, description, category |
| 今日の Daily ページ | `Daily DB: Date = today` | 本文全体（MTGログ/準備セクション追記先） |

### ad-hoc

呼び出し元が指定したフィルターに従い、必要なテーブルだけクエリする。

## 出力契約

```yaml
notion_context:
  active_tasks:
    - name:
      status:
      due:
      estimate:
      spent:
      project:
      url:
  overdue_tasks: []           # daily-plan モード時
  due_soon_tasks: []          # daily-plan モード時
  task_details:               # doing/waiting タスクのページ本文抜粋
    - url:
      latest_handoff:         # 最新の「## 引き継ぎ (YYYY-MM-DD)」の内容
      latest_waiting_reason:  # 最新の「## 待ち状態 (YYYY-MM-DD)」の内容
  daily:
    today_page_url:
    today_plan_tasks: []      # 「## 今日の予定」のパース結果（daily-review 用）
    inbox_items: []           # 「## inbox」の内容（daily-plan 用）
    existing_sections: []     # 既存セクション名の一覧
  projects: []                # meeting モード時
  people: []                  # meeting モード時
  words: []                   # meeting モード時
```

---

## ガードレール

- モードに不要なデータはクエリしない。
- data source ID が利用可能な場合、`Notion:search` ではなく `Notion:query-database` を使う。
- 引き継ぎメモと待ち理由はタスクページ本文から取得する。Daily ページからではない。
- タスクページ本文の取得は doing/waiting タスク（daily-plan 用）または計画タスク（daily-review 用）に限定する。全タスクの本文は取得しない。
- このスキルは**読み取り専用** — ページの作成・更新は行わない。
