---
name: project-report
description: 指定期間のプロジェクト別に、進捗・アクティブ作業・ブロッカー・消費時間をまとめたレポートを生成する。
metadata:
  short-description: プロジェクト進捗レポートを生成
  trigger: weekly-plan / monthly-plan からの内部呼び出し
  connectors:
    - Notion
  internal-skills:
    - config-load
---

# Project Report

プロジェクト別に進捗と時間消費をまとめるレポートを生成する内部スキル。

---

## 入力

- `resolved_databases`: config-load の出力
- `date_range`: 対象期間（デフォルト: 直近7日間）
- オプション: `project_filter`

## Step 1: データ収集

以下のクエリを実行する。

**期間内に完了したタスク:**
```
Tasks DB: status = "done" AND Completed >= {date_range_start} AND Completed <= {date_range_end}
```

**アクティブタスク（プロジェクト別）:**
```
Tasks DB: status in ("todo", "doing", "waiting")
```

**プロジェクト一覧:**
```
Projects DB: status in ("doing")
```

`project_filter` が指定されている場合は各クエリに Project フィルターを追加。

**Daily 作業ログ（オプション）:**
```
Daily DB: Date >= {date_range_start} AND Date <= {date_range_end}
→ 各ページ本文の「## やったこと」セクションを読む
```

## Step 2: プロジェクトごとに集計

各プロジェクトについて以下を算出する：

- 完了タスク数と一覧
- アクティブタスク数（doing / waiting / todo 別）
- 消費時間（`spent` プロパティの合計。データがあれば）
- 待ち項目とその理由
- リスク・ブロッカー（期限超過、stale doing、長期 waiting）

## Step 3: レポートを表示

```markdown
## プロジェクトレポート (YYYY-MM-DD – YYYY-MM-DD)

### PJ-X
- **完了**: タスクA, タスクB（計 2件）
- **作業中**: タスクC (doing), タスクD (todo)
- **待ち**: タスクE — レビュー待ち (3日経過)
- **リスク**: タスクE が3日間 waiting。タスクF が overdue。
- **消費時間**: 12h（データあり）/ 不明（データなし）
- **次のアクション**: タスクE のレビューをフォロー

### PJ-Y
- **完了**: なし
- **作業中**: タスクG (doing)
- **待ち**: なし
- **リスク**: 今週の進捗なし
- **消費時間**: 不明
- **次のアクション**: 優先度を確認

### サマリー
| プロジェクト | 完了 | doing | waiting | todo | リスク |
|-------------|------|-------|---------|------|--------|
| PJ-X | 2 | 1 | 1 | 1 | ⚠️ |
| PJ-Y | 0 | 1 | 0 | 0 | ⚠️ |
```

---

## ガードレール

- 事実と推奨を区別する。「次のアクション」は推奨であることを明示する。
- 時間データ（`spent`）が欠落・不完全な場合、推定せず「不明」と明記する。
- プロジェクトの Status プロパティはユーザーが依頼しない限り更新しない。
- このスキルは読み取り専用（レポート生成のみ）。
