# タスクリスト: システム構成資料作成

## Phase 1: ディレクトリ・準備

- [x] `docs/system-overview/` ディレクトリを作成する

## Phase 2: system-architecture.md 作成

- [x] `docs/system-overview/system-architecture.md` を作成する
  - システム全体図（コンポーネント一覧・接続関係）
  - 本番環境AWSインフラ（VPC・Lambda・RDS・S3・CloudFront・Route53・DynamoDB・SQS・EC2）
  - 外部サービス連携（Firebase/FCM・Liquid eKYC・AWS SES・Apple/Google課金）
  - ローカル開発環境（Docker構成・コンテナ一覧・ポート）

## Phase 3: application-architecture.md 作成

- [x] `docs/system-overview/application-architecture.md` を作成する
  - 設計思想（Clean Architecture + DDD）
  - レイヤー構成と責務
  - 依存関係の方向
  - データフロー（HTTPリクエスト〜レスポンス）
  - ドメインモデル（集約・エンティティ）
  - ForUser / Admin 分離パターン
  - 主要コンポーネント一覧（ディレクトリ構造）

## Phase 4: feature-overview.md 作成

- [x] `docs/system-overview/feature-overview.md` を作成する
  - 機能カテゴリ一覧
  - 認証・アカウント管理
  - プロフィール管理
  - マッチング機能
  - コミュニケーション機能（メッセージ・スタンプ）
  - 検索機能
  - 課金・サブスクリプション（iOS/Android）
  - その他機能（ブロック・通報・eKYC・プッシュ通知・広告・名刺OCR）
  - APIエンドポイント一覧（認証不要 / 認証必要）

---

## 申し送り事項

（実装完了後に記載）
