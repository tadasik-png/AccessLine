# AI・副業・非属人動画ラボ projects 初期設定レポート

## 実行日

2026-06-14

## 実行内容

- AccessLineに `projects/` を追加
- `projects/_template/` に事業別管理テンプレートを追加
- `projects/ai-side-hustle-video-lab/` に今回のYouTubeチャンネル用プロジェクトを作成
- 初期キャンペーン `youtube-non-personal-lab` を作成
- 1本目動画 `videos/001/` の `marketing_brief.md`、`video_brief.md`、`quality_review.md`、`production_handoff.md` を作成
- ai-video-studio-kit側に `runs/{run}/brief.md` の受け取りルールを追加
- ai-video-studio-kit側に `runs/ai-lab-001/brief.md` を作成
- AccessLineの `README.md`、`AGENTS.md`、秘書AI標準フロー、memoryを更新

## 判断

`projects/_template/` のフォルダ名はテンプレート用途として残し、実プロジェクトは `ai-side-hustle-video-lab` とした。

`video-production` は動画生成パッケージ名と混同しやすく、事業やチャンネルの中身が分かりにくいため、プロジェクト名としては採用しなかった。

## 主な保存先

- プロジェクト: `projects/ai-side-hustle-video-lab/`
- テンプレート: `projects/_template/`
- 1本目動画ブリーフ: `projects/ai-side-hustle-video-lab/campaigns/youtube-non-personal-lab/videos/001/`
- ai-video-studio-kit受け取りブリーフ: `/Users/tadasi/Documents/ai-video-studio-kit/skills/video-production/runs/ai-lab-001/brief.md`

## 次にやること

1. 1本目の `script.json` または台本ドラフトを作成する
2. 5人ペルソナに対して品質レビューする
3. ai-video-studio-kitで `scenes.json`、音声、composition、レンダリングへ進む
4. 海外・国内参考チャンネル調査を行い、初期10本の動画テーマを確定する
