# AccessLine AI Company

AccessLineは、CodexをAI社員チームとして使うための作業フォルダです。
リサーチ部、企画部、ライティング部、開発部、マーケティング部、品質管理部、経営管理部に役割を分け、個人事業・副業・コンテンツ制作を進めます。

## 何に使うか

- AIを使って稼ぐための事業構築
- Codex活用
- note販売
- YouTube Shorts制作
- AI画像・AI動画制作
- 業務自動化
- CSV分析
- 販売ページ作成
- コンテンツ制作管理

## 最初に読むファイル

1. `00_company/mission.md`
2. `AGENTS.md`
3. `00_company/rules.md`
4. `shared/knowledge/business_rules.md`
5. 対象事業がある場合は `projects/{project}/project.md`
6. 必要な部署の `AGENTS.md`

## 部署の使い分け

- リサーチ部: 市場調査、競合調査、YouTubeやnoteのネタ調査
- 企画部: 商品企画、コンテンツ企画、導線設計
- ライティング部: note記事、販売文、台本、メール文面
- 開発部: Codex作業、業務自動化、CSV処理、ツール作成
- マーケティング部: 販売ページ、SNS、集客、改善案
- 品質管理部: 誤字脱字、論理、実行可能性、リスク確認
- 経営管理部: 事業方針、優先順位、月次振り返り

## 仕事を依頼する流れ

初心者は、まず秘書AIに依頼することを基本にします。
秘書AIが依頼内容を整理し、必要なら質問し、担当部署へ振り分けます。

基本の流れ:

1. 秘書AIに依頼する
2. 秘書AIが目的、成果物、担当部署、確認事項を整理する
3. 対象事業がある場合は `projects/{project}/` の前提情報を確認する
4. 商品・note・YouTube・SNS制作では、必要に応じて5人ペルソナを作る
5. 必要に応じて `shared/inbox/instructions/` に指示書を作る
6. 担当部署が必要な `AGENTS.md` や `skills/` を参考に作業する
7. 成果物を `shared/outputs/` または `projects/{project}/campaigns/` に保存する
8. 報告を `shared/inbox/reports/` または `00_secretary_department/final_reports/` に残す
9. 重要な判断を `memory/decision_log.md` に追記する

慣れてきたら、上級者や定型作業では `shared/inbox/instructions/` に直接指示書を書いても構いません。
迷った場合は、秘書AI経由を基本にします。

## 5人ペルソナ起点の制作ルール

商品、note、YouTube、SNS、販売ページなどを作るときは、本文や台本を作る前に「ターゲット客5人のペルソナ」を確認します。
これは、誰に向けた内容かが曖昧なまま制作を進めないためです。

基本の流れ:

1. リサーチ結果、読者の悩み、競合、コメント、レビューなどを確認する
2. `shared/knowledge/persona_content_rules.md` に沿ってターゲット客5人を作る
3. `skills/persona-content-system/SKILL.md` の手順で、悩み、不安、購入条件、必要なCTAを整理する
4. `shared/tasks/persona_content_workflow_template.md` を使い、本文や台本のどこで各ペルソナに答えるか決める
5. その後に、構成作成、本文作成、販売文作成へ進む
6. 公開前に `06_quality_department` が、5人それぞれに4点未満の評価がないか確認する

担当の目安:

- 主担当: `02_planning_department`
- 補助担当: `05_marketing_department`
- 本文・台本反映: `03_writing_department`
- 最終確認: `06_quality_department`

## projectsによる事業別管理

事業、チャンネル、商品ごとに前提情報が変わる場合は、`projects/` に専用フォルダを作ります。

例:

```text
projects/
  _template/
  ai-side-hustle-video-lab/
```

`projects/{project}/` には、ターゲット、商品、競合、訴求、禁止表現、素材、キャンペーン、動画ごとのブリーフを保存します。

動画制作では、AccessLineで `marketing_brief.md`、`video_brief.md`、`production_handoff.md` を作り、ai-video-studio-kitへ渡して動画化します。

## 秘書AIの使い方

初めて使う場合は、いきなり各部署へ依頼するのではなく、まず秘書AIに依頼内容を渡します。
秘書AIは、目的、成果物、担当部署、確認が必要な点を整理し、必要に応じて質問してから各部署へ仕事を振り分けます。

### 依頼受付テンプレートを使う

秘書AIへ依頼するときは、`00_secretary_department/intake/intake_template.md` を使います。
このテンプレートには、依頼の目的、背景、希望する成果物、対象プロジェクト、参考ファイル、制約条件、希望する保存先、質問してほしい条件、仮定で進めてよい条件を書く欄があります。

使い方は次の通りです。

1. `00_secretary_department/intake/intake_template.md` を開く
2. 分かる範囲で各項目を埋める
3. 未定の項目は「未定」または「秘書AIに提案してほしい」と書く
4. その内容を秘書AIに渡す
5. 秘書AIが必要な質問、担当部署、作業の進め方を整理する

### 秘書AIを通した基本フロー

```text
依頼受付 → 作業計画 → 指示書作成 → 担当部署作業 → 最終報告
```

各ステップの役割は次の通りです。

1. 依頼受付: `00_secretary_department/intake/` に依頼内容を整理します。
2. 作業計画: `00_secretary_department/task_plans/` に作業手順、担当部署、成果物、承認要否を整理します。
3. 指示書作成: `shared/inbox/instructions/` に担当部署向けの指示書を作成します。
4. 担当部署作業: `01_research_department/` から `07_management_department/` のうち、内容に合う部署が作業します。
5. 最終報告: `00_secretary_department/final_reports/` または `shared/inbox/reports/` に、実行内容、成果物の場所、確認事項をまとめます。

### 最初に試す依頼例

まずは、小さくて結果を確認しやすい依頼から試すのがおすすめです。

```text
依頼先: 秘書AI
目的: Codex初心者向けのnote記事テーマを考えたい
背景: AccessLineのAI社員システムを使って、最初の販売用noteを作りたい
希望する成果物:
- note記事テーマ案を5個
- それぞれの想定読者
- 初心者が書きやすい順番
対象プロジェクト: note販売
参考ファイル:
- memory/business_memory.md
- shared/knowledge/business_rules.md
制約条件:
- 稼げると断定しない
- 初心者向けにする
希望する保存先: shared/outputs/reports/
いつ質問してほしいか:
- 読者ターゲットが大きく変わる場合
いつ仮定で進めてよいか:
- テーマ名や順番の調整
```

## 初回運用の完全サンプル

ここでは、初心者が最初に「note記事を作る仕事」を依頼する例で説明します。

### 1. 指示書を作成する

秘書AIに依頼内容を渡し、必要に応じて `shared/inbox/instructions/` に指示書を作ります。
慣れている作業では、ユーザーが直接 `shared/inbox/instructions/` に指示書を書いても構いません。
ファイル名は日付、プロジェクト名、作業内容が分かる名前にします。

例:

```text
shared/inbox/instructions/2026-06-10_codex-note_article-draft.md
```

指示書の中身は、次のように書きます。

```text
依頼先部署: ライティング部
目的: Codex初心者向けのnote記事を作る
背景: AI社員システムの使い方を、初心者にもわかる販売記事にしたい
作ってほしいもの:
- タイトル案10個
- 記事構成案
- 本文ドラフト
- 販売文
参考情報:
- AccessLineはAI社員チームとしてCodexを使う仕組み
- 対象読者は、Codexをまだうまく使えていない個人事業主
希望する保存先: shared/outputs/note/
締切: 未記入
注意点:
- 初心者向けに書く
- 稼げると断定しない
- 専門用語は短く説明する
```

### 2. ライティング部で作業する

Codexに依頼するときは、次のように伝えます。

```text
shared/inbox/instructions/2026-06-10_codex-note_article-draft.md を読んで、
03_writing_department/AGENTS.md と skills/note-writing/SKILL.md に沿って作業してください。
成果物は shared/outputs/note/ に保存し、作業報告を shared/inbox/reports/ に作成してください。
```

### 3. 成果物を保存する

ライティング部の成果物は `shared/outputs/note/` に保存します。

例:

```text
shared/outputs/note/2026-06-10_codex-note_article-draft.md
```

保存する内容は、タイトル案、構成案、本文ドラフト、販売文です。

### 4. 報告書を作成する

作業が終わったら、`shared/inbox/reports/` に報告書を作ります。

例:

```text
shared/inbox/reports/2026-06-10_codex-note_writing-report.md
```

報告書には、作成したもの、保存先、未解決の点、次に確認してほしいことを書きます。

### 5. 品質管理部でレビューする

公開前に、品質管理部へ確認を依頼します。

```text
shared/outputs/note/2026-06-10_codex-note_article-draft.md を、
06_quality_department/AGENTS.md に沿ってレビューしてください。
誤字脱字、初心者への分かりやすさ、誇大表現、販売前のリスクを確認し、
結果を shared/outputs/reports/ に保存してください。
```

レビュー結果の保存例:

```text
shared/outputs/reports/2026-06-10_codex-note_quality-review.md
```

### 6. 改善を反映する

レビュー結果を見て、修正が必要な場合はライティング部に戻します。

```text
shared/outputs/reports/2026-06-10_codex-note_quality-review.md の指摘をもとに、
shared/outputs/note/2026-06-10_codex-note_article-draft.md を改善してください。
重要な表現変更がある場合は、変更前に確認してください。
```

改善後は、報告書を更新し、重要な判断があれば `memory/decision_log.md` に残します。

## shared/inboxのファイル命名ルール

`shared/inbox/` に置くファイルは、後から探しやすい名前にします。

基本形:

```text
YYYY-MM-DD_プロジェクト名_作業内容.md
```

例:

```text
2026-06-10_codex-note_article-draft.md
2026-06-10_youtube-shorts_research.md
2026-06-10_sales-page_approval.md
2026-06-10_csv-analysis_error.md
```

命名のポイント:

- 日付は `YYYY-MM-DD` 形式にします。
- プロジェクト名は短く書きます。
- 作業内容は `instruction`、`report`、`question`、`approval`、`error` などが分かる言葉にします。
- 日本語ファイル名でもよいですが、英数字にすると他のツールでも扱いやすくなります。

## 部署間の標準ワークフロー

基本の流れは次の通りです。

```text
リサーチ部 → 企画部 → ライティング部 → 品質管理部 → マーケティング部 → 経営管理部
```

各部署の役割:

1. リサーチ部: 市場、競合、読者の悩み、ネタを調べる
2. 企画部: 商品、記事、動画、販売導線を企画する
3. ライティング部: 記事、台本、販売文、告知文を書く
4. 品質管理部: 誤字、論理、リスク、分かりやすさを確認する
5. マーケティング部: タイトル、CTA、販売導線、改善案を作る
6. 経営管理部: 優先順位、月次振り返り、意思決定を整理する

小さい作業では、すべての部署を通す必要はありません。
ただし、公開前や販売前のコンテンツは、品質管理部の確認を通すことを推奨します。

## memoryの更新タイミング

`memory/` は、AI社員が次回以降も同じ前提で動けるようにするための記録場所です。

次のタイミングで更新します。

- 事業方針を変更したとき
- 商品コンセプトを決めたとき
- ターゲット読者を変更したとき
- 価格や販売場所を決めたとき
- 重要な判断をしたとき
- 失敗から学びがあったとき
- プロジェクトを開始、停止、完了したとき
- 月次レビュー後

保存先の目安:

- `memory/business_memory.md`: 事業テーマ、ターゲット、商品、集客チャネル、重要方針
- `memory/project_memory.md`: 進行中プロジェクト、制作中コンテンツ、保留課題、次の作業
- `memory/decision_log.md`: 決定したこと、理由、選ばなかった案、次に確認すること

## 指示の例

```text
依頼先部署: ライティング部
目的: note販売用の記事を作る
背景: Codex初心者向けに、AI社員の作り方を売りたい
作ってほしいもの: 有料noteの構成案と本文ドラフト
希望する保存先: shared/outputs/note/
注意点: 初心者向けに、専門用語を減らす
```

## inboxの役割

- `instructions/`: AI社員への依頼
- `reports/`: 作業完了報告
- `questions/`: 作業中の確認事項
- `approvals/`: 公開、販売、削除、変更などの承認依頼
- `errors/`: エラー、失敗、再発防止メモ

## outputsの役割

- `note/`: note本文、記事、販売文
- `youtube/`: YouTube企画、台本、構成表
- `scripts/`: スクリプト、コード、自動化ファイル
- `reports/`: 調査、レビュー、月次などのレポート
- `templates/`: 繰り返し使うテンプレート類
- `prompts/`: 画像生成・動画生成プロンプト
- `images/`: 画像ファイル、画像素材

## 運用のコツ

- 1つの依頼には、目的を1つだけ書きます。
- 完璧な指示より、まず小さく依頼して改善します。
- 決定事項は必ず `memory/decision_log.md` に残します。
- よく使う作業は `skills/` の手順書に追加します。
- 公開前や販売前は、品質管理部で確認します。
