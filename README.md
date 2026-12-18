# 集落マップ（village-map）

Godot 4.3 で動く、日本の集落をイメージした縦横1kmのマップです。
起動すると探索モード（自由カメラ）で始まります。生成に少し時間がかかります（画面に進行状況が出ます）。

## 操作方法

- クリック: 視点操作を開始（Escで解除）。マウスドラッグでも視点を動かせます
- WASD / 矢印キー: 移動
- Q / E、Space / Ctrl: 上下
- Shift: 高速移動
- マウスホイール: 移動速度の調整
- 数字キー 1〜6: 視点へ移動
  - 1 空撮 / 2 駅前 / 3 神社 / 4 寺 / 5 駅 / 6 アパート
- H: 操作説明の表示切替
- スマホ: ドラッグで視点、画面下のボタンで移動と視点切替

## ローカルで開く場合

1. Godot 4.3（standard版）を入手: https://godotengine.org/download/archive/4.3-stable/
2. Godotのプロジェクトマネージャーで「インポート」からこのフォルダの `project.godot` を選ぶ
3. プロジェクトを開いて実行（F5）

## スクリーンショットモード（開発用）

引数に視点名と出力パスを渡すと、その視点で1枚撮って終了します。

```sh
godot --path . --resolution 1280x720 -- aerial /tmp/shot.png
# 視点: aerial / ground / shrine / temple / station / apartment
```

## 素材について

- テクスチャの一部は Poly Haven の CC0 素材、残りは自前生成です（`textures/LICENSE.txt` 参照）
- HUDフォントは Noto Sans CJK JP のサブセットです（`fonts/LICENSE.txt` 参照、SIL Open Font License 1.1）

Eniair Works

v0.3: 生成をフレーム分割し、静的オブジェクトをMultiMesh統合（約30,800→約2,000ノード）。スマホ/Webで生成中に落ちる問題への対策。
