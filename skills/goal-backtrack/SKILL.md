---
name: goal-backtrack
description: 目標の最終状態から逆算して週次報告マイルストーンを定義し、不足する作業を特定する。
metadata:
  short-description: 目標を週次マイルストーンに逆算
  trigger: monthly-plan からの内部呼び出し
  connectors:
    - Notion
  internal-skills:
    - config-load
---

# Goal Backtrack

目標の最終状態から逆算して週次マイルストーンを定義する。`monthly-plan` の Step 3 で呼ばれる。

---

## 入力

- `goal_title`: 目標タイトル
- `deadline`: 目標の期限
- `completion_condition`: 完了条件
- `project`: 関連プロジェクト
- `resolved_databases`: config-load の出力

## Step 1: 現状を把握

関連プロジェクトのアクティブタスクを取得する：

```
Tasks DB: status in ("todo", "doing", "waiting") AND Project = {project}
```

目標に関連する既存の進捗を把握する。

## Step 2: 報告スケジュールを確認

> 「この目標の進捗をどこで報告しますか？」
> - ミーティング名: ?
> - 曜日: ?
> - 対象期間: ?（「前週の作業」「今週の作業」など）

## Step 3: 最終状態を確認

> 「{deadline} までに達成すべき最終状態は何ですか？」

ユーザーの回答を `{final_state}` として記録する。

## Step 4: 逆算してマイルストーンを定義

`{deadline}` から逆算して、各報告日に何を報告できる状態にすべきかを定義する。

考慮事項：
- 各マイルストーンは**成果ベース**（「〇〇が完了している」）で書く。「〇〇に取り組んでいる」は不可。
- 既存タスクがマイルストーンの作業に対応する場合、紐付ける。
- 対応するタスクがない作業は `{missing_work}` としてマークする。

## Step 5: マイルストーンテーブルを提示

```
**最終目標**: {goal_title}
**期限**: {deadline}
**完了条件**: {final_state}

| 報告日 | 報告すべき内容 | 必要な作業 | 既存タスク |
| --- | --- | --- | --- |
| 06-06 | API 設計完了 | 仕様書作成、レビュー | タスクA (doing) |
| 06-13 | 実装完了 | コーディング、テスト | (なし → 要作成) |
| 06-20 | ステージング検証完了 | デプロイ、E2Eテスト | (なし → 要作成) |
| 06-27 | 本番リリース完了 | リリース、監視 | (なし → 要作成) |

この内容でよいですか？（修正があれば教えてください）
```

## Step 6: 出力を返す

呼び出し元（monthly-plan）に以下を返す：

```yaml
milestones:
  - report_date: "YYYY-MM-DD"
    outcome: "API 設計完了"
    work_needed: "仕様書作成、レビュー"
    existing_tasks: ["タスクA"]
    missing_work: []
  - report_date: "YYYY-MM-DD"
    outcome: "実装完了"
    work_needed: "コーディング、テスト"
    existing_tasks: []
    missing_work: ["コーディング", "テスト作成"]
```

---

## ガードレール

- マイルストーンは**成果ベース**にする。「作業中」「取り組んでいる」は成果ではない。
- 前提が不明確な場合はユーザーに確認する — 推測でマイルストーンを埋めない。
- タスクを直接作成しない — `missing_work` として返し、`task-reconcile` に委ねる。
