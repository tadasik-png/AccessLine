# projects 運用ルール

`projects/` は、事業・チャンネル・商品ごとにマーケティング情報と制作物を分けて管理する場所です。

## 目的

- 事業ごとのターゲット、商品、競合、訴求、禁止表現を混ぜない
- 台本作成前にマーケティング情報を整理する
- AccessLineで企画し、ai-video-studio-kitで動画化する流れを追跡できるようにする

## 基本構成

```text
projects/
  _template/
  project-name/
    project.md
    offer.md
    audience.md
    personas.md
    competitors.md
    marketing_strategy.md
    content_policy.md
    asset_inventory.md
    research/
    scripts/
    assets/
    campaigns/
      campaign-name/
        campaign_brief.md
        videos/
          001/
            marketing_brief.md
            video_brief.md
            yukkuri-script.json
            quality_review.md
            production_handoff.md
```

## 使い分け

- `project.md`: 事業やチャンネルの全体方針
- `offer.md`: 収益化商品、導線、CTA
- `audience.md`: 想定視聴者と悩み
- `personas.md`: 5人ペルソナ
- `competitors.md`: 競合、海外参考、差別化
- `marketing_strategy.md`: 訴求軸、コンテンツ柱、導線
- `content_policy.md`: 禁止表現、注意表現、法務・規約メモ
- `asset_inventory.md`: 使える素材、音声、BGM、立ち絵、利用条件
- `campaigns/*/videos/*/production_handoff.md`: ai-video-studio-kitへ渡す最終指示

## ai-video-studio-kitとの分担

- AccessLine: リサーチ、ペルソナ、訴求、台本、品質確認
- ai-video-studio-kit: 音声生成、画像・素材配置、Remotion構成、レンダリング

動画生成前は、必ず `production_handoff.md` を作成してから ai-video-studio-kit に渡します。
