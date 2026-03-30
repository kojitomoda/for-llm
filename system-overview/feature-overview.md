# 機能概要・APIエンドポイント一覧

**プロジェクト名**: biztree バックエンドAPI
**作成日**: 2026-03-30

---

## 1. 機能カテゴリ一覧

| カテゴリ | 概要 |
|---------|------|
| 認証・アカウント | 電話番号/メール認証・ログイン・アカウント作成・削除 |
| プロフィール管理 | プロフィール編集・画像アップロード・位置情報更新 |
| マッチング | Like/Bad・マッチ解消・マッチ候補表示 |
| コミュニケーション | メッセージ送受信・スタンプリアクション・画像共有 |
| ユーザー検索 | キーワード検索・エリア検索 |
| 本人確認（eKYC） | Liquid eKYC連携による本人確認 |
| 課金・サブスクリプション | iOS/Android課金 (FREE / PREMIUM) |
| 通知設定 | プッシュ通知・メール通知のON/OFF設定 |
| ユーザー管理 | ブロック・通報・興味あり一覧 |
| マスターデータ | 業種・都道府県・市区町村一覧取得 |
| コンテンツ | 広告画像・ニュース画像配信 |
| 名刺OCR | 名刺画像からのテキスト読み取り |

---

## 2. 認証・アカウント管理

### 新規登録フロー

```
[電話番号入力]
    → POST /api/verification-by-tel     … SMSに認証コードを送信
    → POST /api/verification-by-tel/verify … コードを検証
    → [メールアドレス入力]
    → POST /api/verification-by-email   … メールに認証コードを送信
    → POST /api/verification-by-email/verify … コードを検証
    → POST /api/ocr-by-business-card    … (オプション) 名刺OCRでプロフィール情報を自動入力
    → POST /api/create-account          … アカウント作成 → Sanctumトークン発行
```

### ログインフロー

```
[電話番号ログイン]
    → POST /api/login-by-tel            … 電話番号で認証コードを送信・検証 → Sanctumトークン発行

[メールアドレスログイン]
    → POST /api/login-by-email          … メールで認証コードを送信・検証 → Sanctumトークン発行
```

### アカウント管理

| 機能 | エンドポイント |
|------|-------------|
| アカウント削除 | DELETE /api/delete-account |
| ログアウト | POST /api/logout |

---

## 3. プロフィール管理

### 機能一覧

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| プロフィール取得（自分） | GET /api/me | 認証ユーザー自身の全情報取得 |
| プロフィール更新 | POST /api/profile | ニックネーム・業種・スキル等を更新 |
| 編集制限確認 | GET /api/profile/edit-limit | フィールドごとの編集可否確認（レート制限） |
| 他ユーザープロフィール取得 | GET /api/users/{userId} | 他ユーザーのプロフィール表示 |
| 画像アップロード | POST /api/upload-image | S3に画像をアップロードしてURLを返す |
| 位置情報更新 | PUT /api/location | 現在地（緯度・経度）を更新 |
| スタートアップ情報 | GET /api/startup | アプリ起動時に必要な初期データを一括取得 |

### プロフィール項目

| 項目 | 内容 |
|------|------|
| ニックネーム | 表示名（最大100文字） |
| 会社名 | 所属会社（最大100文字） |
| 業種 | メイン業種（複数選択可） |
| サブ業種 | 業種の細分類 |
| 協業スタイル | 共同受注・外注/受託・代理店等 |
| 関与スタイル | 提案のみ・実務対応・継続対応等 |
| 活動エリア | 都市・地域（複数選択可） |
| 提供スキル | 提供できるスキル（最大10件） |
| 希望スキル | 相手に望むスキル（最大10件） |
| NG事項 | 避けたい条件（最大10件） |
| 自己紹介 | フリーテキスト |
| プロフィール画像 | メイン画像 + サブ画像（複数枚） |

### レート制限

特定フィールドは **60日間に1回** しか編集できません。
頻繁な変更によるマッチング精度低下を防ぐ仕組みです。

---

## 4. マッチング機能

### フロー

```
[マッチ候補表示]
    GET /api/match-candidates           … 条件に合うユーザー一覧を取得

[アクション]
    POST /api/like                      … Likeを送る
    POST /api/bad                       … Badを送る（非表示）

[マッチ成立]
    互いにLikeした場合 → マッチング成立（バックグラウンドジョブで処理）
    → プッシュ通知送信

[マッチ後の機能]
    GET /api/interested-users           … 自分にLikeを送ってきたユーザー一覧
    DELETE /api/matches/{matchId}       … マッチ解消
```

### 特記事項

- **Badしたユーザー**: デフォルト7日間は再表示されない（設定可変）
- **マッチ成立**: SQSキュー経由でバックグラウンドジョブ（`CreateMatchJob`）として非同期処理

---

## 5. コミュニケーション機能

### メッセージ機能

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| メッセージ一覧（サマリー） | GET /api/messages | マッチ相手ごとのメッセージ最新情報 |
| メッセージ取得 | GET /api/messages/{matchId} | 特定マッチのメッセージ履歴 |
| 新着メッセージ取得 | GET /api/messages/{matchId}/new | 最新メッセージのポーリング |
| メッセージ送信 | POST /api/messages/{matchId} | テキストまたは画像メッセージを送信 |
| 通知クリア | POST /api/clear-message-notification | メッセージタブの未読通知をリセット |

### スタンプリアクション

| 機能 | エンドポイント |
|------|-------------|
| リアクション用スタンプ一覧 | GET /api/stamp-for-message-reaction |
| スタンプをメッセージに付ける | POST /api/messages/{messageId}/reaction-stamp |
| スタンプを外す | DELETE /api/messages/{messageId}/reaction-stamp |

### 画像共有機能（マッチ成立後）

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| 画像共有を許可 | POST /api/matches/{matchId}/image-share | 相手に自分の画像を公開 |
| 画像共有を解除 | DELETE /api/matches/{matchId}/image-share | 画像公開を取り消す |
| 画像共有状態確認 | GET /api/matches/{matchId}/image-share-status | 相互の共有状態を取得 |

---

## 6. 検索機能

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| ユーザー検索 | GET /api/search-users | 業種・スキル等でフィルタリング検索 |
| エリア検索 | POST /api/search-users-by-area | 現在地からの距離でユーザーを検索（PostGIS使用） |

---

## 7. 本人確認（eKYC）

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| eKYCステータス確認 | GET /api/ekyc/status | 本人確認の進捗状態を取得 |
| eKYC申請フォームURL送信 | POST /api/ekyc/form-url | Liquid eKYCの申請フォームURLをメールで送信 |

### フロー

```
アプリ → POST /api/ekyc/form-url
      → バックエンドがLiquid eKYC APIでフォームURL生成
      → ユーザーへメール送信
      → ユーザーがフォームで本人確認書類を提出
      → Liquid eKYCが審査
      → 審査結果をコールバック
      → userEntity.ekycVerifiedAt に日時を記録
```

---

## 8. 課金・サブスクリプション

### プラン

| プラン | 説明 |
|-------|------|
| **FREE（無料）** | 基本機能のみ利用可能 |
| **PREMIUM（有料）** | 全機能利用可能 |

### iOS（App Store）

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| サーバー通知受信 | POST /api/app-store-server-notification | App Storeからの購入・更新・解約通知を処理 |

### Android（Google Play）

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| サーバー通知受信 | POST /api/google-play-server-notification | Google PlayのRTDN通知を処理 |

---

## 9. 通知設定

| 機能 | エンドポイント |
|------|-------------|
| プッシュ通知設定取得 | GET /api/notification-setting/push |
| プッシュ通知設定更新 | PUT /api/notification-setting/push |
| メール通知設定取得 | GET /api/notification-setting/email |
| メール通知設定更新 | PUT /api/notification-setting/email |
| デバイストークン登録 | POST /api/device-token |

---

## 10. ユーザー管理

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| ブロック | POST /api/block | 指定ユーザーをブロック |
| ブロック解除 | DELETE /api/block | ブロックを解除 |
| ブロック一覧 | GET /api/blocked-users | ブロック中のユーザー一覧 |
| 通報 | POST /api/report | 問題のあるユーザーを通報 |

---

## 11. 電話番号・メールアドレス変更

ログイン済みユーザーが、電話番号またはメールアドレスを変更する場合のフローです。

| 機能 | エンドポイント |
|------|-------------|
| SMS認証コード送信（変更用） | POST /api/tel/send-code |
| SMS認証コード検証（変更用） | POST /api/tel/send-code/verify |
| メール認証コード送信（変更用） | POST /api/email/send-code |
| メール認証コード検証（変更用） | POST /api/email/send-code/verify |

---

## 12. マスターデータ

| 機能 | エンドポイント | 認証 |
|------|-------------|------|
| 業種一覧取得 | GET /api/industries | 不要 |
| 都道府県一覧取得 | GET /api/prefectures | 不要 |
| 市区町村一覧取得 | GET /api/cities | 不要 |

---

## 13. コンテンツ配信

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| 広告画像取得 | GET /api/advertisement-images | アプリ内広告バナーの画像URL一覧 |
| ニュース画像取得 | GET /api/news-images | お知らせバナーの画像URL一覧 |

---

## 14. その他

| 機能 | エンドポイント | 説明 |
|------|-------------|------|
| 名刺OCR | POST /api/ocr-by-business-card | 名刺画像からニックネーム・会社名等を自動抽出 |

---

## 15. APIエンドポイント一覧

### 認証不要エンドポイント

| メソッド | パス | 機能 |
|---------|-----|------|
| POST | /api/verification-by-tel | SMS認証コード送信（新規登録） |
| POST | /api/verification-by-tel/verify | SMS認証コード検証（新規登録） |
| POST | /api/verification-by-email | メール認証コード送信（新規登録） |
| POST | /api/verification-by-email/verify | メール認証コード検証（新規登録） |
| POST | /api/login-by-tel | 電話番号ログイン |
| POST | /api/login-by-email | メールアドレスログイン |
| GET | /api/industries | 業種一覧 |
| GET | /api/prefectures | 都道府県一覧 |
| GET | /api/cities | 市区町村一覧 |
| POST | /api/ocr-by-business-card | 名刺OCR |
| POST | /api/create-account | アカウント作成 |
| POST | /api/app-store-server-notification | App Storeサーバー通知 |
| POST | /api/google-play-server-notification | Google Playサーバー通知 |

### 認証必要エンドポイント（Sanctumトークン必須）

| メソッド | パス | 機能 |
|---------|-----|------|
| GET | /api/startup | スタートアップ情報 |
| GET | /api/me | 自分のプロフィール取得 |
| POST | /api/profile | プロフィール更新 |
| GET | /api/profile/edit-limit | プロフィール編集制限確認 |
| POST | /api/upload-image | 画像アップロード |
| PUT | /api/location | 位置情報更新 |
| DELETE | /api/delete-account | アカウント削除 |
| POST | /api/logout | ログアウト |
| GET | /api/match-candidates | マッチ候補一覧 |
| GET | /api/interested-users | 興味あり（Like）一覧 |
| POST | /api/like | Like送信 |
| POST | /api/bad | Bad送信 |
| DELETE | /api/matches/{matchId} | マッチ解消 |
| POST | /api/matches/{matchId}/image-share | 画像共有許可 |
| DELETE | /api/matches/{matchId}/image-share | 画像共有解除 |
| GET | /api/matches/{matchId}/image-share-status | 画像共有状態確認 |
| GET | /api/messages | メッセージサマリー |
| GET | /api/messages/{matchId} | メッセージ履歴 |
| GET | /api/messages/{matchId}/new | 新着メッセージ |
| POST | /api/messages/{matchId} | メッセージ送信 |
| POST | /api/messages/{messageId}/reaction-stamp | スタンプリアクション追加 |
| DELETE | /api/messages/{messageId}/reaction-stamp | スタンプリアクション削除 |
| POST | /api/clear-message-notification | メッセージ通知クリア |
| GET | /api/users/{userId} | 他ユーザープロフィール取得 |
| GET | /api/search-users | ユーザー検索 |
| POST | /api/search-users-by-area | エリア検索 |
| POST | /api/block | ブロック |
| DELETE | /api/block | ブロック解除 |
| GET | /api/blocked-users | ブロック一覧 |
| POST | /api/report | 通報 |
| GET | /api/notification-setting/email | メール通知設定取得 |
| PUT | /api/notification-setting/email | メール通知設定更新 |
| GET | /api/notification-setting/push | プッシュ通知設定取得 |
| PUT | /api/notification-setting/push | プッシュ通知設定更新 |
| POST | /api/device-token | デバイストークン登録 |
| POST | /api/email/send-code | メール認証コード送信（変更） |
| POST | /api/email/send-code/verify | メール認証コード検証（変更） |
| POST | /api/tel/send-code | SMS認証コード送信（変更） |
| POST | /api/tel/send-code/verify | SMS認証コード検証（変更） |
| GET | /api/ekyc/status | eKYCステータス確認 |
| POST | /api/ekyc/form-url | eKYCフォームURL送信 |
| GET | /api/stamp-for-message-reaction | リアクション用スタンプ一覧 |
| GET | /api/advertisement-images | 広告画像一覧 |
| GET | /api/news-images | ニュース画像一覧 |