# 要件定義: システム構成資料作成

## 目的

現在のビジネスマッチングシステム「biztree」の構成をクライアントに説明するための資料を作成する。
作成した資料はNotebookLLMにインポートし、図解スライドの生成に使用する。

## 対象読者

- クライアント（技術的背景は必須ではない）
- NotebookLLM（図解スライド生成AIが解釈しやすい構造）

## 成果物

以下3種類の資料を `docs/system-overview/` に作成する:

| ファイル | 内容 | 目的 |
|---------|------|------|
| `system-architecture.md` | システム全体のアーキテクチャ概要 | 技術構成・クラウドインフラの説明 |
| `application-architecture.md` | アプリケーション内部設計 | Clean Architecture・DDD・レイヤー構成の説明 |
| `feature-overview.md` | 機能一覧・APIエンドポイント | 実装済み機能の全体像 |

## 資料の要件

### 1. system-architecture.md
- 本番環境のAWSインフラ構成（Lambda, RDS, S3, CloudFront等）を説明
- ローカル開発環境のDocker構成を説明
- 外部サービス連携（Firebase, Liquid eKYC, Apple/Google購入検証）を含める
- 図解しやすいよう、コンポーネント間の接続・データフローを記述

### 2. application-architecture.md
- Clean Architecture + DDDの設計思想を説明
- 各レイヤー（HTTP層・UseCase層・Service層・Repository層・Entity層）の責務を説明
- ForUser / Admin 分離パターンを説明
- 依存関係の方向・データフローを説明

### 3. feature-overview.md
- 認証フロー（電話番号・メール認証）
- ユーザープロフィール管理
- マッチング機能（Like/Bad/マッチ）
- メッセージング機能
- 検索機能
- eKYC本人確認
- サブスクリプション（iOS/Android課金）
- その他機能（ブロック、通報、プッシュ通知、etc.）
