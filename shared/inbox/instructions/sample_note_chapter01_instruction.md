---
task_id: sample_note_chapter01
state: new
priority: high
owner: 00_secretary_department
department: 03_writing_department
created_at: 2026-06-12
requires_approval: false
---

# 指示書 サンプル：note第1章「AI社員とは何か」

このファイルは、秘書AIがライティング部へ渡す指示書の完成例です。
担当部署は、この指示書を読めば、何を作り、どこに保存し、何に注意するか分かります。

## 目的

9,000円note『AI社員に仕事を任せる方法｜Codexで“ひとり会社”を経営する実践マニュアル』の第1章として、「AI社員とは何か」を初心者向けに説明する本文サンプルを作成する。

## 背景

AccessLineは、CodexをAI社員チームとして運用する実践例です。
読者は、AIを使いたいが、毎回プロンプトを考えるだけで終わってしまい、継続的な成果物作成に結びついていない初心者を想定します。

第1章では、AI社員を「人間の代わりに何でも自動で稼ぐ存在」としてではなく、「役割、手順、保存先、報告ルールを持たせたAIの使い方」として説明してください。

## 担当部署

- 主担当: `03_writing_department`
- 補助担当: `02_planning_department`
- 最終確認: `06_quality_department`、ユーザー

## 作業内容

- `00_secretary_department/intake/sample_note_chapter01_intake.md` を読む。
- `00_secretary_department/task_plans/sample_note_chapter01_task_plan.md` を読む。
- `memory/business_memory.md` と `memory/project_memory.md` を確認する。
- `skills/note-writing/SKILL.md` に沿って本文を書く。
- 第1章本文を `shared/outputs/note/sample_note_chapter01.md` に作成する。
- 作業後、`shared/inbox/reports/sample_note_chapter01_report.md` に作業報告を書く。

## 成果物

保存先:

- `shared/outputs/note/sample_note_chapter01.md`

成果物に含めるもの:

- 章タイトル
- 想定読者
- この章で伝えること
- 第1章本文
- AccessLineでの実例
- 初心者向けチェックリスト
- 次章へのつなぎ

## 参照ファイル

- `00_secretary_department/intake/sample_note_chapter01_intake.md`
- `00_secretary_department/task_plans/sample_note_chapter01_task_plan.md`
- `memory/business_memory.md`
- `memory/project_memory.md`
- `skills/note-writing/SKILL.md`
- `shared/outputs/templates/note_article_template.md`

## 制約条件

- 初心者にも分かる文章にする。
- 「AIに任せれば自動で稼げる」と断定しない。
- 実践手順、テンプレート、実例を重視する。
- Mac環境でAccessLineを使う前提にする。
- APIキー、パスワード、個人情報は書かない。
- パス表記はAccessLineルートからの相対パスにする。

## 仮定

- 読者はCodex初心者またはAI活用初心者。
- 第1章は、note全体の導入後に置かれる章。
- この時点では外部公開せず、教材用サンプルとして作る。

## 承認が必要な点

- 実際に販売用noteへ反映する場合はユーザー確認が必要。
- 外部公開や販売ページ掲載はユーザー承認が必要。

## 完了条件

- `shared/outputs/note/sample_note_chapter01.md` に本文サンプルが保存されている。
- `shared/inbox/reports/sample_note_chapter01_report.md` に作業報告が保存されている。
- 初心者が「AI社員とは何か」を説明できる内容になっている。
