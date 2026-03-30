# 設計書: システム構成資料作成

## アプローチ

コードベース・インフラ構成ファイル・既存ドキュメントを調査し、
NotebookLLMが図解スライドを生成しやすい形式でMarkdown資料を作成する。

## 資料の設計方針

### NotebookLLM対応の構造設計
- 各セクションをH2/H3で明確に区切り、AIが構造を把握しやすくする
- 箇条書き・表・ASCII図を積極活用
- 「〇〇が△△に接続する」という関係性を文章でも明記
- 専門用語には括弧で補足説明を追記

## 作成ファイル

### docs/system-overview/system-architecture.md

#### 構成セクション
1. **システム全体図** - コンポーネント一覧と接続関係
2. **本番環境インフラ（AWS）**
   - ネットワーク構成（VPC・サブネット）
   - Compute（Lambda + API Gateway）
   - Database（Aurora Serverless v2 PostgreSQL）
   - キャッシュ（DynamoDB）
   - キュー（SQS）
   - ストレージ（S3）
   - CDN（CloudFront）
   - DNS（Route53）
   - モニタリング（EC2 Nightwatch）
   - 外部サービス（Firebase/FCM, Liquid eKYC, AWS SES）
3. **ローカル開発環境（Docker）**
   - コンテナ構成
   - ポート一覧

### docs/system-overview/application-architecture.md

#### 構成セクション
1. **設計思想** - Clean Architecture + DDDの組み合わせ
2. **レイヤー構成と責務**
3. **依存関係の方向**
4. **データフロー（HTTPリクエスト〜レスポンス）**
5. **ドメインモデル（集約・エンティティ）**
6. **ForUser / Admin 分離パターン**
7. **主要コンポーネント一覧**

### docs/system-overview/feature-overview.md

#### 構成セクション
1. **機能カテゴリ一覧**
2. **認証・アカウント管理**
3. **プロフィール管理**
4. **マッチング機能**
5. **コミュニケーション機能**
6. **検索機能**
7. **課金・サブスクリプション**
8. **その他機能**
9. **APIエンドポイント一覧**

## ディレクトリ構成

```
docs/
└── system-overview/
    ├── system-architecture.md
    ├── application-architecture.md
    └── feature-overview.md
```
