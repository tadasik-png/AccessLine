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

### 2026-06-14 day01-bonus-packageをai-video-studio-kitへ改名

- 日付: 2026-06-14
- 決定したこと: `/Users/tadasi/Documents/day01-bonus-package` を `/Users/tadasi/Documents/ai-video-studio-kit` へ改名し、AccessLineと補助スクリプト内の参照名も更新する。
- 理由: `day01` は講座日付由来で、現在の用途である動画制作、動画編集、非属人動画、ゆっくり風動画の制作キットという実態が伝わりにくいため。今後の事業運用では、`ai-video-studio-kit` の方が役割を説明しやすい。
- 選ばなかった案: `video-production`。動画生成だけに見え、video-editingやゆっくり風動画も含む実態とズレるため採用しない。
- 影響するファイル・作業: AccessLine内の `production_handoff.md`、`projects/`、`memory/`、`README.md`、`AGENTS.md`、`ai-video-studio-kit` 内のpackage名とREADME。
- 次に確認すること: 今後のコマンド案内では、必ず `/Users/tadasi/Documents/ai-video-studio-kit/skills/video-production` を使う。

### 2026-06-14 projectsによる事業別管理と動画制作連携

- 日付: 2026-06-14
- 決定したこと: AccessLineに `projects/` を追加し、事業・チャンネル・商品ごとにターゲット、商品、競合、訴求、禁止表現、素材、動画ブリーフを分けて管理する。マーケティング整理はAccessLineで行い、ai-video-studio-kitには `production_handoff.md` で引き渡す。
- 理由: `shared/outputs/` と `memory/` だけでは、複数事業のターゲットや訴求が混ざり、台本精度が落ちるため。動画生成パッケージは制作実行に集中させ、マーケティング判断はAccessLine側に置く方が運用しやすいため。
- 選ばなかった案: ai-video-studio-kit側にマーケティング工程を直接追加する案。動画生成パイプラインが重くなり、事業別の文脈管理がしづらくなるため採用しない。
- 影響するファイル・作業: `projects/README.md`, `projects/_template/`, `projects/ai-side-hustle-video-lab/`, `README.md`, `AGENTS.md`, `00_secretary_department/secretary_standard_workflow.md`, ai-video-studio-kit `video-production/SKILL.md`
- 次に確認すること: 1本目の動画台本を作成し、`production_handoff.md` から ai-video-studio-kit の `runs/{run}/brief.md` へ渡せるか確認する。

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
