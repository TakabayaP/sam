# sam — あなたのAI秘書（タスク管理システム）

**Claude Cowork + Notion** で動くタスク管理システム。自然言語でタスク・プロジェクト・日次/週次のリズムを管理する。

## アーキテクチャ

| レイヤー | 技術 |
|---------|------|
| タスク保存 | Notion Database |
| AIインターフェース | Claude Cowork |
| コネクター | Notion / Slack |
| 自動化 | Cowork Plugin + Skills |

## 配布方針

`sam` は Cowork Plugin として配布する。大量の Skill を個別に共有・インストールするのではなく、用途ごとに複数 Skill を Plugin にまとめる。

Skill 単体の組織共有は、`bootstrap` のような小さい単発ワークフローには使えるが、`daily-plan` / `daily-review` / `weekly-plan` などをまとめて配る用途には向かない。複数 Skill を一括で入れたい場合は Plugin を使う。

Plugin はレベル別に分ける:

| Plugin | 対象 | 含める Skill |
|--------|------|--------------|
| `sam-core` | Lv.1 / 初期導入 | `bootstrap`, `config-load`, `notion-collect`, `slack-collect`, `task-list`, `daily-plan`, `daily-review`, `meeting-log`, `meeting-prep`, `word-capture`, `person-capture`, `inbox-triage` |
| `sam-weekly` | Lv.2 | `weekly-plan`, `task-audit`, `project-report` |
| `sam-advanced` | Lv.3 | `monthly-plan`, `goal-backtrack`, `task-reconcile` |

初回利用者は `sam-core` だけをインストールし、必要になったら `sam-weekly` / `sam-advanced` を追加する。

## 命名規則

スキル名は `{ドメイン}-{アクション}` の形式で統一する。

- **ドメイン**：操作対象（`daily`, `weekly`, `monthly`, `task`, `meeting`, `project`, `goal`, `inbox`, `word`, `person` など）
- **アクション**：動詞の原形（`plan`, `review`, `log`, `list`, `triage`, `clear`, `prep`, `report`, `sync`, `audit`, `capture`, `schedule` など）
- 時間軸のドメインは形容詞形を使う（`daily` / `weekly` / `monthly`）

## スキル設計の思想

ユーザーが直接呼ぶスキルは最小限に絞る。ほとんどのスキルはオーケストレーターから呼ばれるか、AI が文脈を見て自動的に使う。

```
ユーザー
  └─ daily-plan（朝）
  │    ├─ config-load（Notion DB 接続情報の解決）
  │    ├─ notion-collect（関連する Notion 文脈の取得）
  │    ├─ task-list（アクティブタスク一覧）
  │    ├─ overdue-clear（overdue があれば）
  │    └─ daily-schedule（時間割まで組みたい場合）
  └─ daily-review（夕方）
  │    ├─ config-load
  │    ├─ slack-collect（当日の Slack 文脈の取り込み）
  │    ├─ notion-collect
  │    ├─ task-list
  │    └─ task-sync（未完了タスクのステータス更新）
  └─ weekly-plan（週初め）
       ├─ config-load
       ├─ notion-collect
       ├─ task-list
       ├─ task-audit（due・見積もり未設定を解消）
       └─ project-report（進捗確認）
```

---

## スキル一覧

### ユーザーが呼ぶスキル

普段使いはこれだけ。習熟度に合わせて段階的に使い始める。

#### Lv.1 — 入門：毎日のリズムをつかむ

| スキル | タイミング | やること |
|--------|----------|---------|
| `daily-plan` | 朝 | 今日中にやることを決める。overdue 確認 → 優先度設定 → タスクリスト確定 |
| `daily-review` | 夕方 | 今日の振り返り。やったこと記録・タスクステータス更新・引き継ぎメモ |
| `meeting-log` | MTG 後 | 文字起こし・メモを取得/整理し、要約・決定事項・フォローアップタスクを起票 |
| `meeting-prep` | MTG 前 | Notion のコンテキストを使って事前資料・アジェンダを作成 |

#### Lv.2 — 中級：週単位で管理する

| スキル | タイミング | やること |
|--------|----------|---------|
| `weekly-plan` | 週初め | 今週の計画を立てて各日にタスクを割り振る |

#### Lv.3 — 上級：月・目標を管理する

| スキル | タイミング | やること |
|--------|----------|---------|
| `monthly-plan` | 月初め | 月次ロードマップ策定。`project-report`, `goal-backtrack`, `task-reconcile` をまとめて実行 |

#### セットアップ

| スキル | タイミング | やること |
|--------|----------|---------|
| `bootstrap` | 初回のみ | Notion DB と Config Page を作成してシステムをセットアップ |

### AI が自動で使うスキル（3）

ユーザーが直接呼ぶ必要はない。会話の文脈から AI が判断して使う。

| スキル | 発動条件 |
|--------|---------|
| `word-capture` | 新しい用語・固有名詞が出てきたとき |
| `person-capture` | 新しい人物の情報が出てきたとき |
| `inbox-triage` | inbox にアイテムが溜まっているとき |

### オーケストレーターから呼ばれるスキル（11）

ユーザーは意識しなくていい内部処理。

| スキル | 呼び出し元 | やること |
|--------|----------|---------|
| `config-load` | 全スキル | Config Page を読み、Notion DB の data source ID を解決する |
| `notion-collect` | 全スキル | タスク・プロジェクト・daily・人物・用語など、処理に必要な Notion 文脈を取得する |
| `slack-collect` | `daily-review`, `meeting-log` | 関連 Slack スレッドを読み込み、タスク・人物・用語・決定事項の文脈として使う |
| `task-list` | `daily-plan`, `daily-review`, `weekly-plan` | アクティブタスク一覧。overdue・期日間近をハイライト |
| `daily-schedule` | `daily-plan`（Lv.2以上） | レーン・見積もり付きの今日の時間割を作成 |
| `overdue-clear` | `daily-plan` | overdue タスクを1件ずつ処理して0件にする |
| `task-sync` | `daily-review` | タスクのステータスを実績に合わせて更新 |
| `task-audit` | `weekly-plan` | タスクの棚卸し：due・見積もり未設定を解消 |
| `project-report` | `weekly-plan`, `monthly-plan` | プロジェクト別の進捗・消費時間を集約 |
| `goal-backtrack` | `monthly-plan` | 目標から逆算してマイルストーンテーブルを作成 |
| `task-reconcile` | `monthly-plan` | マイルストーンと既存タスクを突合して不足タスクを起票 |

## Notion DB スキーマ

```
Tasks DB    — name, status, due, estimate, spent, tags, project（Projects への Relation）
Projects DB — name, status, budget
Daily DB    — date, total_hours, location
Words DB    — term, reading, description, category
People DB   — name, role, team, slack_id, notes
```

**status の値：** `todo` / `doing` / `waiting` / `done` / `closed` / `paused`

**見積もりの値：** フィボナッチ数列 — `0.25, 0.5, 1, 2, 3, 5, 8, 13` 時間。5時間超は分割を検討。

---

## Config Page

`sam` は Notion DB の接続情報を **Config Page** に保存する。Config Page は単なる Notion page で、専用の Config DB は作らない。

`bootstrap` は5つの DB を作成した後、同じ親ページ配下に `Sam Config` ページを作成し、各 DB の URL と data source ID を本文に記録する。

```yaml
sam:
  version: 1
  databases:
    projects:
      url: https://...
      data_source_id: collection://...
    tasks:
      url: https://...
      data_source_id: collection://...
    daily:
      url: https://...
      data_source_id: collection://...
    words:
      url: https://...
      data_source_id: collection://...
    people:
      url: https://...
      data_source_id: collection://...
```

ローカルファイルを使える環境では、`.sam/config.json` に Config Page の URL と data source ID をキャッシュしてよい。DB ID は頻繁に変わらないため、通常のスキル実行ではローカルキャッシュを優先し、Notion への追加 fetch を避ける。

DB ID の正本は Notion の Config Page とし、ローカルキャッシュは再生成可能な高速化用データとして扱う。

```json
{
  "version": 1,
  "config_page_url": "https://...",
  "databases": {
    "projects": {
      "url": "https://...",
      "data_source_id": "collection://..."
    },
    "tasks": {
      "url": "https://...",
      "data_source_id": "collection://..."
    },
    "daily": {
      "url": "https://...",
      "data_source_id": "collection://..."
    },
    "words": {
      "url": "https://...",
      "data_source_id": "collection://..."
    },
    "people": {
      "url": "https://...",
      "data_source_id": "collection://..."
    }
  },
  "updated_at": "2026-05-22T00:00:00Z"
}
```

### `config-load`

`config-load` は、後続スキルが Notion DB を操作する前に使う小さい内部スキル。

解決順:

1. ユーザーが Config Page URL / ID を明示していればそれを使う
2. `.sam/config.json` に全 DB の `data_source_id` が揃っていればそれを使う
3. `.sam/config.json` に `config_page_url` があれば Config Page を読み、ローカルキャッシュを更新する
4. Cowork の project / folder instructions に `Sam Config` URL があればそれを使う
5. Notion search で title 完全一致 `Sam Config` を探す
6. 複数見つかった場合はユーザーに選ばせる
7. 見つからない場合は `bootstrap` の実行を案内する

ローカルキャッシュの data source ID で Notion 操作が失敗した場合は、Config Page を読み直してキャッシュを更新してから再試行する。

出力契約:

```yaml
resolved_databases:
  projects_data_source_id: collection://...
  tasks_data_source_id: collection://...
  daily_data_source_id: collection://...
  words_data_source_id: collection://...
  people_data_source_id: collection://...
```

後続スキルは DB を直接探索せず、`config-load` の出力を使う。

---

## 基本ルール

- **2分ルール**：2分以内に終わるものはすぐやる。タスク登録不要。
- **Overdue 優先**：朝の予定決めでは、overdue を全件処理してから今日のタスクを決める。
- **レーン管理**：同じレーン内のタスクは順序依存で並行不可。異なるレーン間は並行実施可能。
- **引き継ぎメモ**：1日の終わりに途中のタスクへ `## 引き継ぎ (YYYY-MM-DD)` セクションを追記する。

---

## セットアップ

1. Claude Cowork で Notion コネクターをインストール
2. `bootstrap` を実行して5つの Notion DB と Config Page を作成
3. Config Page URL を Cowork の project / folder instructions に保存する
4. 翌朝 `daily-plan` を実行してスタート
