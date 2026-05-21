---
name: slack-collect
description: 指定した日付範囲のユーザーの Slack アクティビティ（スレッド、決定事項、アクションアイテム）を収集する。
metadata:
  short-description: ワークフロー用の Slack コンテキスト収集
  trigger: 他スキルからの内部呼び出し（daily-review, meeting-log）
  connectors:
    - Slack
  internal-skills: []
---

# Slack Collect

ユーザーの業務に関連する Slack コンテキストを収集し、構造化して返す内部スキル。**Notion への書き込みは行わない。構造化されたデータを呼び出し元に返すだけ。**

---

## 入力

呼び出し元が以下を渡す：

- `date_range`: 対象日付（例: 今日、今週）
- オプション: `channel_filter`, `project_keywords`, `meeting_title`

## Step 1: ユーザーのメッセージを検索

以下の検索を実行する：

**ユーザーが投稿したメッセージ:**
```
from:me after:{date_range_start} before:{date_range_end}
```

**ユーザーがメンションされたメッセージ（コネクターがサポートしている場合）:**
```
to:me after:{date_range_start} before:{date_range_end}
```

`channel_filter` があれば `in:#channel-name` を追加。
`project_keywords` があればキーワードを追加。

## Step 2: 参加スレッドを特定・優先順位付け

検索結果からユーザーが参加したスレッドを特定する。

スレッドが多い場合（20件超）の優先順位：

1. **ユーザーが直接メンションされたスレッド** — 最優先
2. **ユーザーが投稿し、他者の返信があるスレッド** — 高
3. **TODO / アクション / 決定の言語パターンを含むスレッド** — 高
4. **ユーザーが投稿のみで返信がないスレッド** — 低（TODO/メモがなければスキップ）

上位20件を処理対象とし、残りは件数のみ報告する。

## Step 3: スレッドを読み込む

処理対象の各スレッドについて `slack_read_thread` でスレッド全体を読む。

長いスレッド（30メッセージ超）の場合、以下を優先的に抽出する：
- ユーザーのメッセージとその前後の文脈
- ユーザーへの直接メンション
- 明示的な TODO / アクション / 決定の言語パターン

## Step 4: スレッドから情報を抽出

各スレッドから以下を抽出する：

- **チャンネル名**
- **スレッド URL（permalink）**
- **参加者**: スレッドに投稿した人の一覧
- **サマリー**: 2〜3文の要約
- **決定事項**: 明確に決まったこと
- **アクションアイテム**: 「〇〇する」「〇〇してほしい」「TODO」等
- **プロジェクト関連**: プロジェクト名が言及されていれば紐付け
- **人物情報**: 新しい人物の役割やチーム
- **用語**: 初出の社内用語やサービス名

## Step 5: タスク候補を生成

アクションアイテムのうち、タスクとして登録すべきものを `task_candidates` にまとめる。

各候補に以下を付与する：
- `title`: アクションの要約
- `source_url`: **Slack メッセージの permalink**（必須）
- `evidence`: アクションを示す元メッセージの短い引用（1〜2文）
- `suggested_project`: 文脈から推定（不明なら空）
- `suggested_due`: 文脈から推定（不明なら空）
- `suggested_estimate`: 文脈から推定（不明なら空）

**この時点ではタスクを作成しない。Notion にも書き込まない。**

## Step 6: 出力を返す

```yaml
slack_context:
  date_range: "YYYY-MM-DD ~ YYYY-MM-DD"
  activity_summary: "N件のスレッドに参加。主なトピック: ..."
  threads_processed: 15
  threads_skipped: 5
  threads:
    - channel: "#channel-name"
      url: "https://workspace.slack.com/archives/C.../p..."
      participants: ["user1", "user2"]
      summary: "..."
      decisions: ["..."]
      action_items: ["..."]
  task_candidates:
    - title: "APIドキュメント更新"
      source_url: "https://workspace.slack.com/archives/C.../p..."
      evidence: "「来週までにAPI仕様書を更新して」— 田中さん"
      suggested_project: "PJ-X"
      suggested_due: "YYYY-MM-DD"
      suggested_estimate: "2h"
  people_updates:
    - name: "鈴木さん"
      context: "PJ-X の新メンバーとして #dev で紹介された"
      source_url: "https://..."
  word_updates:
    - term: "ARR"
      context: "年間経常収益の意味で #sales で使われていた"
      source_url: "https://..."
  project_updates:
    - project: "PJ-X"
      context: "リリース日が来週に決定"
      source_url: "https://..."
```

---

## ガードレール

- Slack スレッドの生テキストをそのまま返さない — 要約してソース URL を付ける。
- タスク候補には必ず `source_url`（permalink）と `evidence`（短い引用）を含める。
- **Notion への書き込みは行わない。** 構造化データを返すのみ。タスク作成や People/Words 登録は呼び出し元の責任。
- Slack アクセスに失敗した場合はエラー情報を返し、呼び出し元が Slack なしで続行できるようにする。
- 検索結果が多すぎる場合、優先順位に従って上位20件を処理し、残りは件数のみ報告する。
