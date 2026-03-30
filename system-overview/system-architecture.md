# システムアーキテクチャ概要

**プロジェクト名**: biztree（ビジネスマッチングアプリ バックエンドAPI）
**ドメイン**: biz-tree.net
**作成日**: 2026-03-30

---

## 1. システム全体図

```
[モバイルアプリ (iOS / Android)]
        |
        | HTTPS
        v
[API Gateway (AWS)] ─────────────────────────────────────────────────
        |                                                            |
        v                                                            |
[Lambda: web関数]                                              [Lambda: queue worker]
  PHP 8.2 / Bref                                              PHP 8.2 / Bref
  Laravel 12                                                  Laravel 12
        |                                                            |
        |──── DB接続 ──────────────────────────────────────────────> [Aurora Serverless v2]
        |                                                           PostgreSQL 15
        |──── キャッシュ ──────────────────────────────────────────> [DynamoDB]
        |
        |──── ファイル保存 ────────────────────────────────────────> [S3 (ストレージ)]
        |
        |──── プッシュ通知 ────────────────────────────────────────> [Firebase FCM]
        |
        |──── メール送信 ──────────────────────────────────────────> [AWS SES]
        |
        |──── 本人確認 ────────────────────────────────────────────> [Liquid eKYC]
        |
        |──── Firestoreチャット ───────────────────────────────────> [Google Cloud Firestore]
        |
        |──── 課金検証 (iOS) ──────────────────────────────────────> [Apple App Store]
        |──── 課金検証 (Android) ──────────────────────────────────> [Google Play]
        |
        v
[SQS キュー] ──────────────────────────────────────────────────────> [Lambda: queue worker]

[S3 (アセット)] ──> [CloudFront CDN] ──> モバイルアプリへ静的配信
                    assets.biz-tree.net

[Route53] ──> biz-tree.net → API Gateway Custom Domain
[Route53] ──> assets.biz-tree.net → CloudFront

[EC2 (Nightwatch)] ──> Laravel監視・ログ収集
```

---

## 2. 本番環境インフラ（AWS）

### 2-1. ネットワーク構成

| コンポーネント | 詳細 |
|--------------|------|
| **VPC** | CIDR: 10.0.0.0/16 / DNSホスト名・DNS解決を有効化 |
| **パブリックサブネット** | ap-northeast-1a・1b（Internet Gateway経由で公開） |
| **プライベートサブネット** | ap-northeast-1a・1b（Lambda・RDSを配置。外部から直接アクセス不可） |
| **Internet Gateway** | VPCからインターネットへの出口 |
| **NAT Gateway** | プライベートサブネットからインターネットへのアウトバウンド通信用 |

**設計ポイント**: Lambda関数・RDSはプライベートサブネットに配置し、セキュリティを確保。

---

### 2-2. コンピューティング（Lambda + API Gateway）

#### Lambda関数

| 関数名 | 用途 | ランタイム | タイムアウト |
|-------|------|----------|------------|
| **web** | HTTPリクエスト処理（メインAPI） | php-82-fpm (Bref) | 28秒 |
| **artisan** | Artisanコマンド実行（マイグレーション等） | php-82-console (Bref) | 12分 |
| **queue worker** | バックグラウンドジョブ処理 | php-82 (Bref) | 15分 |

**Provisioned Concurrency（予約済み同時実行）**: web関数に5インスタンスを常時起動し、コールドスタート遅延を回避。

**Bref（ブレフ）**: PHPをAWS Lambda上で動かすためのフレームワーク。`php-82-fpm` ランタイムを使用。

**PHP拡張機能レイヤー**:
- `gd` - 画像処理
- `redis` - Redisクライアント
- `grpc` - Google Cloud連携（Firebase等）

#### API Gateway

| 項目 | 詳細 |
|------|------|
| タイプ | HTTP API |
| カスタムドメイン | biz-tree.net |
| SSL証明書 | ACM (ap-northeast-1) |

---

### 2-3. データベース（Aurora Serverless v2）

| 項目 | 詳細 |
|------|------|
| エンジン | PostgreSQL 15（PostGIS拡張対応） |
| タイプ | Aurora Serverless v2（トラフィックに応じて自動スケール） |
| 配置 | プライベートサブネット（VPC内） |
| 接続 | Lambda関数からプライベートネットワーク経由でアクセス |
| 地理空間機能 | PostGIS拡張 → エリア検索（緯度経度ベース）に使用 |

---

### 2-4. キャッシュ（DynamoDB）

| 項目 | 詳細 |
|------|------|
| サービス | AWS DynamoDB |
| 用途 | Laravelキャッシュ・セッション保存 |
| 理由 | Lambdaはサーバーレスのため、インメモリキャッシュが使用不可。DynamoDBを永続キャッシュとして使用 |

---

### 2-5. キュー（SQS）

| 項目 | 詳細 |
|------|------|
| サービス | AWS SQS（Simple Queue Service） |
| 用途 | バックグラウンドジョブのキューイング |
| 処理例 | マッチング作成ジョブ・ユーザー画像削除ジョブ |
| ワーカー | Lambda queue worker関数がSQSを監視し、ジョブを実行 |

---

### 2-6. ファイルストレージ（S3）

| バケット | 用途 |
|---------|------|
| **ストレージバケット** (`biztree-production-storage-*`) | ユーザーアップロード画像・ファイルの保存 |
| **アセットバケット** (`biztree-production-assets-*`) | Viteビルド済みフロントエンドアセット |

---

### 2-7. CDN（CloudFront）

| 項目 | 詳細 |
|------|------|
| ドメイン | assets.biz-tree.net |
| オリジン | S3アセットバケット |
| 用途 | JS・CSSなどの静的アセットを世界中に高速配信 |
| SSL証明書 | ACM (us-east-1 ※ CloudFrontは必ずus-east-1のACM証明書を使用) |

---

### 2-8. DNS（Route53）

| レコード | 向き先 |
|---------|-------|
| `biz-tree.net` | API Gateway カスタムドメイン |
| `assets.biz-tree.net` | CloudFront ディストリビューション |

---

### 2-9. モニタリング（EC2 Nightwatch）

| 項目 | 詳細 |
|------|------|
| サービス | Laravel Nightwatch |
| インフラ | EC2インスタンス（VPC内プライベートサブネット） |
| 用途 | Laravelのリクエスト・例外・ジョブ・クエリのモニタリング |
| 通信 | Lambda → EC2プライベートIPに対してログ送信 (ポート2407) |
| サンプリング設定 | リクエスト: 10% / 例外・コマンド: 100% |

---

### 2-10. シークレット管理（Systems Manager Parameter Store）

機密情報はコードに含めず、AWS SSM Parameter Storeで安全に管理。

| パラメータ | 内容 |
|-----------|------|
| `/biztree/app/production/key` | LaravelアプリケーションキーAPP_KEY |
| `/biztree/database/production/password` | データベースパスワード |
| `/biztree/firebase/service-account` | Firebase Admin SDK認証情報 |
| `/biztree/google-play/service-account` | Google Playサービスアカウント |
| `/biztree/nightwatch/production/token` | Nightwatch認証トークン |
| `/biztree/liquid-ekyc/production/api-key` | Liquid eKYC APIキー |

---

## 3. 外部サービス連携

### 3-1. Firebase（Google）

| 機能 | サービス | 用途 |
|------|---------|------|
| **プッシュ通知** | Firebase Cloud Messaging (FCM) | マッチング・メッセージ着信通知 |
| **チャットデータ** | Google Cloud Firestore | メッセージの既読管理・リアルタイムデータ |

---

### 3-2. Liquid eKYC（本人確認）

| 項目 | 詳細 |
|------|------|
| サービス | Liquid eKYC（株式会社Liquid） |
| 用途 | ユーザーの本人確認（eKYC: electronic Know Your Customer） |
| フロー | アプリ → バックエンド → Liquid eKYC API → 審査結果をコールバック |
| API URL | `https://applicantjs-i-api.liquid-ekyc.com` |

---

### 3-3. メール送信（AWS SES）

| 項目 | 詳細 |
|------|------|
| サービス | AWS Simple Email Service (SES) |
| 送信元 | noreply@biz-tree.net |
| 用途 | メール認証コード送信・各種通知メール |

---

### 3-4. 課金検証

| プラットフォーム | 連携先 | 用途 |
|---------------|-------|------|
| **iOS** | Apple App Store サーバー通知 | サブスクリプション購入・更新・解約の検証 |
| **Android** | Google Play サーバー通知 (RTDN) | サブスクリプション購入・更新・解約の検証 |

---

## 4. ローカル開発環境（Docker）

ローカル開発はDocker Composeを使用し、本番環境に近い構成で動作確認できる。

### 4-1. コンテナ構成

| コンテナ名 | Dockerイメージ | 役割 | ポート |
|----------|--------------|------|-------|
| `laravel-app` | カスタムビルド (PHP 8.2-FPM) | Laravelアプリケーション本体 | - (Nginx経由) |
| `nginx-webserver` | nginx:alpine | リバースプロキシ・Webサーバー | 80 |
| `postgres-db` | postgis/postgis:15-3.3 | データベース（PostGIS拡張付きPostgreSQL） | 5432 |
| `mailpit` | axllent/mailpit | メール送受信テスト用ローカルSMTPサーバー | 8025 (UI), 1025 (SMTP) |
| `redis-cache` | redis:7.4-alpine | キャッシュ・セッション（本番のDynamoDB相当） | 6379 |
| `laravel-queue-worker` | カスタムビルド (PHP 8.2) | Laravel Horizonキューワーカー | - |

### 4-2. 本番環境とのマッピング

| ローカル（Docker） | 本番（AWS） |
|-----------------|-----------|
| Nginx + PHP-FPM | Lambda (php-82-fpm / Bref) |
| PostgreSQL (Docker) | Aurora Serverless v2 PostgreSQL |
| Redis | DynamoDB |
| Mailpit | AWS SES |
| Laravel Horizon | Lambda queue worker |

### 4-3. テスト環境

| 項目 | 詳細 |
|------|------|
| データベース | PostgreSQL + PostGIS（Docker内に専用テストDB） |
| フレームワーク | PHPUnit (Laravel標準) |
| カバレッジ | HTML形式でレポート生成可能 |
| 静的解析 | PHPStan |
| コードフォーマット | Laravel Pint (PSR-12準拠) |

---

## 5. デプロイフロー

```
[開発者] コードをGitHubにPush
        |
        v
[Serverless Framework] デプロイコマンド実行
        |
        |── Lambda関数をパッケージ化 (src/ ディレクトリ)
        |── CloudFormation (template.yaml) でAWSリソースを管理
        |── serverless.yaml で Lambda / API Gateway をデプロイ
        |
        v
[AWS Lambda] 新バージョンにアップデート
        |
        v
[deploy-assets.sh] フロントエンドアセットをS3にアップロード
        |
        v
[CloudFront] キャッシュ無効化 → 最新アセットが配信される
```

**インフラ管理ツール**:
- **AWS SAM** (`template.yaml`): VPC・RDS・S3・CloudFront等の基盤インフラ
- **Serverless Framework** (`serverless.yaml`): Lambda関数・API Gatewayのデプロイ