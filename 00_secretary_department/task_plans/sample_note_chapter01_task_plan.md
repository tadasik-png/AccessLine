# 作業計画 サンプル：note第1章「AI社員とは何か」

このファイルは、秘書AIが受付メモをもとに作る作業計画の完成例です。
作業の順番、担当部署、成果物、保存先を先に決めることで、初心者でも迷わず進められます。

## タスク概要

- タスク名: note第1章「AI社員とは何か」本文サンプル作成
- 目的: 9,000円noteの第1章として、AI社員システムの考え方を初心者向けに説明する
- 背景: AccessLineを実践例として、Codexを秘書AI・部署AI・品質管理AIとして運用する方法を教材化する
- 優先度: high
- 期限: サンプル作成のため未設定

## 担当部署

- 主担当: `03_writing_department`
- 補助担当: `02_planning_department`
- レビュー: `06_quality_department`
- 最終確認: ユーザー

## 作業ステップ

1. 秘書AIが受付内容を整理する。
2. 秘書AIが `shared/inbox/instructions/sample_note_chapter01_instruction.md` にライティング部向け指示書を作る。
3. ライティング部が `skills/note-writing/SKILL.md` と `shared/outputs/templates/note_article_template.md` を参照する。
4. ライティング部が第1章本文サンプルを `shared/outputs/note/sample_note_chapter01.md` に作成する。
5. 作業結果を `shared/inbox/reports/sample_note_chapter01_report.md` に報告する。
6. 秘書AIが `00_secretary_department/final_reports/sample_note_chapter01_final_report.md` に最終報告をまとめる。

## 成果物

- 成果物名: note第1章「AI社員とは何か」本文サンプル
- 保存先: `shared/outputs/note/sample_note_chapter01.md`
- 形式: Markdown

## 参照ファイル

- `00_secretary_department/intake/sample_note_chapter01_intake.md`
- `memory/business_memory.md`
- `memory/project_memory.md`
- `skills/note-writing/SKILL.md`
- `shared/outputs/templates/note_article_template.md`
- `00_secretary_department/secretary_standard_workflow.md`

## 制約条件

- 初心者向けに、専門用語は短く説明する。
- 誇大広告や「必ず稼げる」表現を避ける。
- AccessLineルートからの相対パスで書く。
- 実在の顧客情報や個人情報は含めない。
- 既存ファイルは削除しない。

## 仮定

- 第1章は、9,000円noteの導入直後に置く章とする。
- 読者はCodex初心者またはAI活用初心者とする。
- AI社員は、人間の雇用ではなく「AIに役割、手順、保存先、報告ルールを持たせる運用方法」と定義する。

## ユーザー確認が必要な点

- 実際に販売用noteへ反映する前の最終確認
- 価格、販売ページ、公開タイミングに関わる判断

## 承認が必要な操作

- 外部公開
- 販売ページへの掲載
- 既存の正式note本文への大幅反映

## 完了条件

- 受付メモ、作業計画、指示書、本文サンプル、作業報告、最終報告がそろっている。
- 初心者が「依頼から納品までの流れ」を追える。
- 本文サンプルが第1章として読める品質になっている。

## 次の引き継ぎ先

- `03_writing_department`: 本文作成
- `06_quality_department`: 公開前レビュー
- `00_secretary_department`: 最終報告
