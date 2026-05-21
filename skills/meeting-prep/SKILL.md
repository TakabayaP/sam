---
name: meeting-prep
description: Notion と Slack のコンテキストから、ミーティング用の簡潔な事前資料を Daily ページに書き込む。
metadata:
  short-description: ミーティング事前資料を作成
  trigger: ユーザーが直接呼ぶ（MTG前）
  connectors:
    - Notion
    - Slack
    - Google Calendar
  internal-skills:
    - config-load
    - notion-collect
    - slack-collect
---

# Meeting Prep

ミーティング前に簡潔で有用な事前資料を作成し、**今日の Daily ページにセクションとして書き込む**。

事前資料の保存先は Daily ページの `## MTG 準備: {title}` セクション。

---

## Step 1: config-load

`config-load` を実行する。

## Step 2: ミーティングを特定

Google Calendar コネクターで今日（または指定日）の予定を取得し、候補を表示する：

```
【今日のミーティング】

| # | 名前 | 時間 | 参加者 |
|---|------|------|--------|
| 1 | チーム定例 | 10:00-11:00 | A, B, C |
| 2 | 1on1 | 14:00-15:00 | D |

どのミーティングの準備をしますか？（番号で選択）
```

Google Calendar が利用できない場合：

> 「ミーティング名と種類（daily/weekly/その他）を教えてください。」

`{meeting_title}`, `{meeting_type}`, `{meeting_participants}` を記録する。

## Step 3: ミーティングタイプと対象期間を決定

| タイプ | 対象期間 |
|--------|---------|
| daily 定例 | 前回の daily 定例以降（不明なら昨日以降） |
| weekly 定例 | 今週（月曜〜今日） |
| その他 | ユーザーに確認 |

タイプが不明な場合はユーザーに確認する：

> 「このミーティングの種類を教えてください。」
> 1. daily 定例（前回から今日まで）
> 2. weekly 定例（今週）
> 3. その他（期間を指定）

## Step 4: Notion コンテキストを収集

`notion-collect` を `meeting-prep` モードで呼ぶ。

**daily の場合:**
```
Tasks DB: status = "done" AND Completed >= {前回定例日}
Tasks DB: status in ("doing", "waiting")
Daily DB: Date >= {前回定例日} AND Date <= today
```

**weekly の場合:**
```
Tasks DB: status = "done" AND Completed >= {今週月曜}
Tasks DB: status in ("todo", "doing", "waiting")
Daily DB: Date >= {今週月曜} AND Date <= today
```

参加者名で People DB を検索して関連情報を取得する。

## Step 5: Slack コンテキストを収集（オプション）

関連チャンネルでの重要な会話があれば `slack-collect` で取得する。

なければスキップ。

## Step 6: 事前資料をドラフト

### daily 定例の場合

```markdown
## MTG 準備: チーム定例 (YYYY-MM-DD)

### 前回からの進捗
- タスクA: 完了
- タスクB: 〇〇まで進めた

### 作業中
- タスクC: △△に取り組み中

### ブロッカー・質問
- タスクD: □□さんのレビュー待ち

### ネクストアクション
- タスクC を完了させる
- タスクE に着手
```

### weekly 定例の場合

```markdown
## MTG 準備: 週次定例 (YYYY-MM-DD)

### 今週のサマリー
- 完了: N 件、作業中: N 件、待ち: N 件

### 完了タスク
| タスク | プロジェクト |
|--------|-------------|

### 作業中
| タスク | プロジェクト | 見積もり残 |
|--------|-------------|-----------|

### 待ち / ブロッカー
| タスク | 理由 | 対応 |
|--------|------|------|

### 決定が必要な事項
- ...
```

## Step 7: ユーザーに確認

> 「この内容でよいですか？追加・修正があれば教えてください。」

修正があれば反映する。

## Step 8: Daily ページに書き込む

今日の Daily ページを取得する（なければ作成）。

ページ本文に `## MTG 準備: {meeting_title}` セクションを**追記**する。同名セクションが既にある場合はユーザーに確認。

**他のセクション（`## 今日の予定`、`## やったこと`、`## 振り返り`、`## MTG ログ: *`、`## inbox` など）は触らない。**

## Step 9: 完了メッセージ

> 「{meeting_title} の準備資料を Daily ページに書きました。」

Daily ページへのリンクを表示する。

---

## ガードレール

- daily prep は1〜2分で話せる分量にする。
- weekly prep はより詳細にしてよいが、実際に報告する内容に絞る。
- PR ステータスや外部ツールの情報が取得できない場合は「未確認」と明記する。捏造しない。
- Daily ページの他セクションを壊さない。
- MTG 準備セクションは追記方式（同じ日に複数ミーティングがあり得る）。
