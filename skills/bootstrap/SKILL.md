---
name: bootstrap
description: sam のセットアップ。5つの Notion DB、Sam Config ページ、ローカル runtime instruction を作成し、.sam/config.json にキャッシュする。
metadata:
  short-description: sam の Notion DB を初期セットアップ
  trigger: ユーザーが直接呼ぶ（初回のみ）
  connectors:
    - Notion
  internal-skills: []
---

# Bootstrap

sam に必要な5つの Notion データベース（Projects, Tasks, Daily, Words, People）、Sam Config ページ、ローカル runtime instruction を作成する。初回セットアップ時に実行する。

ミーティングログと MTG 準備資料は Daily ページの本文にセクションとして記録する。専用の Meetings DB は作らない。

---

## Step 0: 既存の Sam Config を確認

1. Notion で `Sam Config` をタイトル検索する。
2. 見つかった場合：

```
既存の Sam Config が見つかりました：
- URL: https://...

既存の Config を再利用しますか？それとも新しく作成しますか？
1. 再利用する（既存 DB をそのまま使う）
2. 新しく作成する（新規 DB を作る）
```

- **再利用**: Config Page を読み、YAML から data source ID を抽出する。**5つの DB（projects, tasks, daily, words, people）すべての `data_source_id` が揃っているか検証する。** 不足があれば不足分を報告し、新規作成を提案する。すべて揃っていれば Step 8 にジャンプ。
- **新規作成**: Step 1 に進む。

3. 見つからない場合: Step 1 に進む。

## Step 1: 親ページを確認

ユーザーに確認する：

> 「どのページの下にデータベースを作りますか？Notion ページの URL または ID を教えてください。」

`Notion:notion-fetch` でページの存在とアクセス権を確認する。失敗したらエラーを表示して停止。

以降、このページを `{parent_page}` と呼ぶ。

## Step 2: Projects DB を作成

`Notion:notion-create-database` で `{parent_page}` の下に作成する。

```sql
CREATE TABLE (
  "Name"   TITLE,
  "Status" SELECT('todo':gray, 'doing':blue, 'paused':yellow, 'done':green, 'closed':red),
  "Budget" NUMBER
)
```

Title: `Projects`

レスポンスの `<data-source>` タグから `collection://...` を抽出し、`{projects_ds_id}` として保持する。

**抽出に失敗した場合はエラーを表示して停止する。** 推測で進めない。

## Step 3: Tasks DB を作成

`Notion:notion-create-database` で `{parent_page}` の下に作成する。

```sql
CREATE TABLE (
  "Name"      TITLE,
  "Status"    SELECT('todo':gray, 'doing':blue, 'waiting':yellow, 'done':green, 'closed':red, 'paused':orange),
  "Due"       DATE,
  "Estimate"  NUMBER,
  "Spent"     NUMBER,
  "Tags"      MULTI_SELECT('feature':blue, 'bug':red, 'research':purple, 'review':green, 'ops':yellow),
  "Project"   RELATION('{projects_ds_id}'),
  "Started"   DATE,
  "Completed" DATE,
  "Created"   CREATED_TIME
)
```

Title: `Tasks`

`Spent` はタスクの累計消費時間（時間単位）。daily-review で加算更新する。

`{tasks_ds_id}` を抽出・保持する。

## Step 4: Daily DB を作成

```sql
CREATE TABLE (
  "Name"        TITLE,
  "Date"        DATE,
  "Total Hours" NUMBER,
  "MTG Hours"   NUMBER,
  "Location"    SELECT('office':blue, 'remote':green, 'travel':yellow)
)
```

Title: `Daily`

- `Total Hours`: その日の総作業時間。
- `MTG Hours`: その日のミーティング時間（Google Calendar から算出）。

Daily ページの本文には以下のセクションが入る（スキルが書き込む）：
- `## 今日の予定` — daily-plan が書く
- `## やったこと` — daily-review が書く
- `## 振り返り` — daily-review が書く
- `## MTG ログ: {title}` — meeting-log が書く（複数可）
- `## MTG 準備: {title}` — meeting-prep が書く（複数可）
- `## inbox` — ユーザーが自由に書く、inbox-triage が処理する

`{daily_ds_id}` を抽出・保持する。

## Step 5: Words DB を作成

```sql
CREATE TABLE (
  "Term"        TITLE,
  "Reading"     RICH_TEXT,
  "Description" RICH_TEXT,
  "Category"    SELECT('system':blue, 'service':purple, 'person':orange, 'concept':green, 'other':gray),
  "Created"     CREATED_TIME
)
```

Title: `Words`

`{words_ds_id}` を抽出・保持する。

## Step 6: People DB を作成

```sql
CREATE TABLE (
  "Name"     TITLE,
  "Role"     RICH_TEXT,
  "Team"     RICH_TEXT,
  "Slack ID" RICH_TEXT,
  "Notes"    RICH_TEXT,
  "Created"  CREATED_TIME
)
```

Title: `People`

`{people_ds_id}` を抽出・保持する。

## Step 7: Sam Config ページを作成

`{parent_page}` の下に `Sam Config` という Notion ページを作成する。

ページ本文に以下の YAML を書き込む：

```yaml
sam:
  version: 1
  databases:
    projects:
      url: {projects_url}
      data_source_id: {projects_ds_id}
    tasks:
      url: {tasks_url}
      data_source_id: {tasks_ds_id}
    daily:
      url: {daily_url}
      data_source_id: {daily_ds_id}
    words:
      url: {words_url}
      data_source_id: {words_ds_id}
    people:
      url: {people_url}
      data_source_id: {people_ds_id}
```

`{config_page_url}` を保持する。

## Step 8: ローカル配置先を確認（ベストエフォート）

ローカルファイルを使える環境では、`.sam/config.json` と `SAM.md` を置くローカルフォルダをユーザーに確認する。

```
sam のローカルファイルをどこに置きますか？

推奨: ~/Documents/sam

ここには以下を作成します：
- .sam/config.json（Notion DB ID のキャッシュ）
- SAM.md（Cowork Folder instructions / Plugin runtime instruction 用）

別のフォルダを使う場合はパスを教えてください。
ローカルファイルを作らない場合は「スキップ」と答えてください。
```

- ユーザーがパスを指定した場合: そのパスを `{sam_local_dir}` とする。
- ユーザーが推奨値を承認した場合: `~/Documents/sam` を `{sam_local_dir}` とする。
- フォルダが存在しない場合は作成する。
- ローカルファイルを作らない場合は `{sam_local_dir}` を `スキップ` として Step 11 に進む。
- フォルダ作成または書き込み権限の確認に失敗した場合は、理由を伝え、`{sam_local_dir}` を `スキップ` として Step 11 に進む。

以降のローカルファイルは、すべて `{sam_local_dir}` 配下に作成する。

## Step 9: .sam/config.json にキャッシュ（ベストエフォート）

`{sam_local_dir}/.sam/config.json` を作成する：

```json
{
  "version": 1,
  "config_page_url": "{config_page_url}",
  "runtime_instruction_path": "SAM.md",
  "databases": {
    "projects": { "url": "...", "data_source_id": "collection://..." },
    "tasks": { "url": "...", "data_source_id": "collection://..." },
    "daily": { "url": "...", "data_source_id": "collection://..." },
    "words": { "url": "...", "data_source_id": "collection://..." },
    "people": { "url": "...", "data_source_id": "collection://..." }
  },
  "updated_at": "YYYY-MM-DDTHH:MM:SSZ"
}
```

**ローカルファイル書き込みに失敗した場合でもセットアップは成功とする。** ユーザーに以下を伝える：

> 「ローカルキャッシュの作成に失敗しました。Notion の Sam Config ページが正本なので問題ありません。毎回 Config Page を読みに行きます。」

## Step 10: SAM.md を作成（ベストエフォート）

`{sam_local_dir}/SAM.md` を作成する。

`SAM.md` は sam の runtime instruction の正本候補。Cowork がこのファイルを自動で読むとは仮定しない。ユーザーが Cowork Folder instructions に貼る、または Plugin packaging 時に `agents/sam.md` / `skills/sam-start/SKILL.md` へ反映するためのローカル成果物として扱う。

既に `SAM.md` が存在する場合は上書きしない。以下を確認する：

```
既存の SAM.md が見つかりました。
1. 既存ファイルを残して SAM.generated.md を作成する
2. 差分を確認してから SAM.md を更新する
3. 作成をスキップする
```

新規作成する `SAM.md` の内容：

```md
# sam Runtime Instructions

あなたは sam task management system として振る舞う。sam は Claude Cowork + Notion + Slack + Google Calendar を使う個人タスク管理システムである。

## 起動時の標準手順

1. まず `config-load` で Sam Config を解決する。
2. `.sam/config.json` に必要な data source ID が揃っていればそれを優先する。
3. ローカルキャッシュが不足・失敗した場合だけ Notion の Sam Config Page を読む。
4. Config が見つからない場合は `bootstrap` の実行を案内する。

## 標準データソース

- Notion はタスク・プロジェクト・Daily・人物・用語の正本。
- `.sam/config.json` は再生成可能な高速化用キャッシュ。
- Slack は `daily-review` と `meeting-log` で標準的に読む。
- Google Calendar は `daily-plan`, `daily-review`, `meeting-prep` で利用可能な前提。

## 標準スキル選択

- 朝の予定決め: `daily-plan`
- 夕方の振り返り: `daily-review`
- MTG 後: `meeting-log`
- MTG 前: `meeting-prep`
- タスク一覧: `task-list`
- Notion 文脈収集: `notion-collect`
- Slack 文脈収集: `slack-collect`

## Level 1 の境界

- Level 1 では `weekly-plan`, `monthly-plan`, `daily-schedule` を自動実行しない。
- `daily-plan` は今日やるタスクの選定、粗い順序、合計見積もりまで行う。
- 時間割化はユーザーが明示した場合だけ行う。

## 書き込みルール

- Notion に書く前に対象 DB または Daily page を確認する。
- 既存のユーザー記述は消さない。
- sam が生成したセクションは安定した見出しで更新する。
- `daily-review` の `Spent` 更新は同じ日・同じタスクに二重加算しない。
```

**`SAM.md` の書き込みに失敗した場合でもセットアップは成功とする。** ユーザーに以下を伝える：

> 「ローカル runtime instruction の作成に失敗しました。sam は Notion の Sam Config と各 Skill で動作できますが、Cowork Folder instructions に入れるための `SAM.md` は後で作成してください。」

## Step 11: 完了サマリーを表示

```
✅ セットアップ完了

| データベース | リンク | data source ID |
|------------|--------|----------------|
| Projects   | {url}  | collection://... |
| Tasks      | {url}  | collection://... |
| Daily      | {url}  | collection://... |
| Words      | {url}  | collection://... |
| People     | {url}  | collection://... |

Config Page: {config_page_url}
ローカルフォルダ: {sam_local_dir or スキップ}
ローカルキャッシュ: {sam_local_dir}/.sam/config.json ✅ / スキップ / ❌（Config Page が正本）
Runtime instructions: {sam_local_dir}/SAM.md ✅ / スキップ / ❌（Cowork Folder instructions への反映を推奨）

ミーティングログ・準備資料は Daily ページの本文にセクションとして記録されます。

次のステップ:
1. `SAM.md` を作成した場合は、内容を Cowork Folder instructions または Plugin の main agent instruction に反映
2. ローカルファイルをスキップした場合は、必要になったタイミングで `SAM.md` と `.sam/config.json` を作成
3. 明朝 `daily-plan` を実行してスタート
```

---

## ステータス値リファレンス

| 値 | 意味 |
|----|------|
| `todo` | 未着手 |
| `doing` | 実施中 |
| `waiting` | 他者待ち |
| `done` | 完了 |
| `closed` | 棄却 |
| `paused` | 一時停止 |

## 見積もりリファレンス

フィボナッチ数列のみ使用: `0.25, 0.5, 1, 2, 3, 5, 8, 13` 時間。
5時間超のタスクは着手前に分割すること。

## Daily ページのセクション構成

| セクション | 書き込むスキル | 扱い |
|-----------|--------------|------|
| `## 今日の予定` | daily-plan | 生成ブロック（sam が置換可） |
| `## やったこと` | daily-review | 生成ブロック（sam が置換可） |
| `## 振り返り` | daily-review | 生成ブロック（sam が置換可） |
| `## MTG ログ: {title}` | meeting-log | 追記（複数可、上書きしない） |
| `## MTG 準備: {title}` | meeting-prep | 追記（複数可、上書きしない） |
| `## inbox` | ユーザー / inbox-triage | ユーザー所有（sam は処理後に項目を除去のみ） |
| その他 | ユーザー | ユーザー所有（sam は触らない） |

---

## ガードレール

- 親ページの確認前にデータベースを作成しない。
- DB は依存順で作成する（Projects → Tasks の順。Tasks は Projects への Relation を持つ）。
- `<data-source>` タグから data source ID を抽出する。推測しない。
- いずれかの DB 作成ステップが失敗したらエラーを表示して停止する。
- 既存 `Sam Config` の再利用時は5つの data source ID がすべて揃っていることを検証する。
- ローカル配置先をユーザー確認なしに決めない。推奨デフォルトは `~/Documents/sam`。
- `.sam/config.json` の書き込み失敗はセットアップ全体を失敗にしない。
- 既存 `SAM.md` を無断で上書きしない。
- `SAM.md` は Cowork が自動読込するとは仮定せず、Folder instructions または Plugin runtime instruction に反映するためのファイルとして扱う。
