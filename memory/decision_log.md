# 意思決定ログ

重要な判断をしたら、このファイルに記録します。
後から「なぜそう決めたか」を確認するための場所です。

## 記録テンプレート

```text
日付:
決定したこと:
理由:
選ばなかった案:
影響するファイル・作業:
次に確認すること:
```

## ログ

### 2026-06-12 保存先ルールと初心者導線の統一

- 日付: 2026-06-12
- 決定したこと: 保存先ルールを統一し、初心者は秘書AI経由を基本にする。上級者や定型作業では、直接 `shared/inbox/instructions/` を使ってもよい。現在の事業方針と9,000円note企画を `memory/business_memory.md` と `memory/project_memory.md` に記録する。
- 理由: 保存先や依頼入口が複数に見えると、初心者が最初の操作で迷うため。AccessLineを9,000円note教材として見せるには、実践例としての前提と進行中プロジェクトをMemoryに残す必要があるため。
- 選ばなかった案: すべての依頼を直接 `shared/inbox/instructions/` に統一する案。初心者には指示書作成自体が負担になるため、秘書AI経由を基本とした。
- 影響するファイル・作業: `AGENTS.md`、`README.md`、`00_secretary_department/AGENTS.md`、`00_secretary_department/secretary_standard_workflow.md`、`memory/business_memory.md`、`memory/project_memory.md`
- 次に確認すること: 完成サンプル一式を作り、秘書AI経由の流れが初心者にとって実際に分かりやすいか確認する。

### 2026-06-11 5人ペルソナ起点コンテンツ制作システムの追加

- 日付: 2026-06-11
- 決定したこと: リサーチ結果をもとにターゲット客5人のペルソナを作り、5人全員の悩み、不安、購入条件をコンテンツへ反映する手順を新規スキルとして追加する
- 理由: note、YouTube、商品企画、販売文の制作で「誰に向けた内容か」が曖昧になると、満足度や購入率が下がるため
- 選ばなかった案: 既存の `note-writing` や `youtube-research` 手順へ直接組み込む案。既存手順を複雑にしすぎないため、横断的に使える新規手順にした
- 影響するファイル・作業: `skills/persona-content-system/SKILL.md`、`shared/tasks/persona_content_workflow_template.md`、`shared/knowledge/persona_content_rules.md`
- 次に確認すること: 実際のnote記事またはYouTube企画で使い、5人ペルソナ評価が制作品質の改善につながるか確認する

### 未記入

- 日付:
- 決定したこと:
- 理由:
- 選ばなかった案:
- 影響するファイル・作業:
- 次に確認すること:
