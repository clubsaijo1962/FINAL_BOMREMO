# FINAL_BOMREMO

2Dパーティボードゲームアプリプロジェクトです。iOS / Android 対応。

## フォルダ構成

```
FINAL_BOMREMO/
├── Assets/
│   ├── Scenes/      # ゲームシーン（画面）
│   ├── Scripts/     # C#スクリプト（ゲームロジック）
│   ├── Sprites/     # 2D画像素材
│   ├── Audio/       # BGM・効果音
│   ├── Prefabs/     # 再利用可能なゲームオブジェクト
│   └── UI/          # UIパーツ
├── Packages/        # Unityパッケージ管理
├── ProjectSettings/ # Unityプロジェクト設定
└── .gitignore       # Git除外設定
```

## 開発フロー

1. Claude Codeがコードや設定を変更して `main` ブランチにプッシュ
2. あなたはPCのターミナルで `git pull origin main` を実行
3. UnityエディタでGameウィンドウをクリックすると変更が自動検出・反映される

## Unity設定（初回のみ必要）

- **Edit → Project Settings → Editor**
  - `Version Control Mode` → `Visible Meta Files`
  - `Asset Serialization Mode` → `Force Text`

## 対象プラットフォーム

- iOS 13.0以上
- Android API Level 22以上（Android 5.1以上）
