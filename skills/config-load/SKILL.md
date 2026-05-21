---
name: config-load
description: sam の Notion データベースの data source ID を解決し、他のスキルが DB を直接検索せずに済むようにする。
metadata:
  short-description: Notion DB の data source ID を解決
  trigger: 他スキルからの内部呼び出し（直接呼ばない）
  connectors:
    - Notion
  internal-skills: []
---

# Config Load

sam の5つの Notion データベースの data source ID を解決する。Notion を操作するすべてのスキルがまずこれを呼ぶ。決定的・軽量・読み取り専用。

---

## Step 1: ユーザー指定を確認

ユーザーが Config Page の URL や ID を明示的に渡しているか確認する。

- 渡されている → その URL/ID で Step 5 に進む。
- 渡されていない → Step 2 に進む。

## Step 2: ローカルキャッシュを確認

`.sam/config.json` が存在するか確認する。

存在する場合、以下の**両方**を検証する：
- 5つの `data_source_id`（`projects`, `tasks`, `daily`, `words`, `people`）がすべて存在する
- `config_page_url` が存在する

| 検証結果 | 次のステップ |
|---------|------------|
| 両方OK | キャッシュの値を使う → Step 7（`source: local-cache`） |
| ID は揃っているが `config_page_url` がない | ID を使いつつ、Step 3 以降で `config_page_url` の解決を試みる |
| ID が不足 + `config_page_url` あり | `config_page_url` で Step 5 に進む |
| ID が不足 + `config_page_url` なし | Step 3 に進む |
| ファイル自体がない | Step 3 に進む |

## Step 3: プロジェクト / フォルダ指示を確認

Cowork のプロジェクト指示またはフォルダ指示に `Sam Config` の URL が含まれているか確認する。

- 見つかった → その URL で Step 5 に進む。
- 見つからない → Step 4 に進む。

## Step 4: Notion 検索

`Notion:search` でタイトル完全一致 `Sam Config` を検索する。

- **1件見つかった** → その URL で Step 5 に進む。
- **複数見つかった** → ユーザーに選ばせる:

```
Sam Config ページが複数見つかりました：

| # | URL | 最終更新 |
|---|-----|---------|
| 1 | https://... | YYYY-MM-DD |
| 2 | https://... | YYYY-MM-DD |

どれを使いますか？（番号で選択）
```

- **見つからない** → エラーを返す:

> 「Sam Config ページが見つかりません。`bootstrap` を実行してセットアップしてください。」

ここで停止。

## Step 5: Config Page を読む

`Notion:notion-fetch` で Config Page を取得する。

ページ本文の YAML から以下を抽出する：

```yaml
sam:
  databases:
    projects:
      data_source_id: collection://...
    tasks:
      data_source_id: collection://...
    daily:
      data_source_id: collection://...
    words:
      data_source_id: collection://...
    people:
      data_source_id: collection://...
```

5つすべて抽出できなければエラーを返す:

> 「Config Page に data source ID が不足しています。`bootstrap` を再実行してください。」

## Step 6: ローカルキャッシュを更新（ベストエフォート）

`.sam/config.json` を作成または更新する：

```json
{
  "version": 1,
  "config_page_url": "{config_page_url}",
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

**ローカルキャッシュの更新に失敗した場合でも、config 解決自体は成功とする。** 解決済み ID を返しつつ、警告を出す：

> ⚠️ ローカルキャッシュの更新に失敗しました。次回も Config Page を読みに行きます。

## Step 7: 出力を返す

呼び出し元に以下を返す。**この出力形式は全スキルが依存するため、変更しない。**

```yaml
resolved_databases:
  projects_data_source_id: collection://...
  tasks_data_source_id: collection://...
  daily_data_source_id: collection://...
  words_data_source_id: collection://...
  people_data_source_id: collection://...
config_page_url: https://...
source: local-cache | config-page | user-provided | notion-search
```

## エラーリカバリ

呼び出し元がキャッシュ済み data source ID で Notion 操作に失敗した場合：

1. Config Page を再取得する（Step 5）。
2. キャッシュを更新する（Step 6、ベストエフォート）。
3. 新しい ID で1回だけリトライする。
4. それでも失敗したら `bootstrap` の再実行を案内する。

---

## ガードレール

- データベースを作成しない。
- Config Page の内容を変更しない。
- ローカルキャッシュと既知の Config Page URL が両方使えない場合にのみ `Notion:search` を実行する。
- data source ID を推測しない — 必ず Config Page または `bootstrap` の出力から取得する。
- ローカルキャッシュの読み書き失敗で config 解決全体を失敗にしない。
- 出力契約の形式を変更しない。
