# アプリケーションアーキテクチャ概要

**プロジェクト名**: biztree バックエンドAPI
**フレームワーク**: Laravel 12 (PHP 8.2)
**設計思想**: Clean Architecture + ドメイン駆動設計（DDD）
**作成日**: 2026-03-30

---

## 1. 設計思想

このプロジェクトは **Clean Architecture（クリーンアーキテクチャ）** と **DDD（ドメイン駆動設計）** を組み合わせています。

| 設計思想 | 役割 | 焦点 |
|---------|------|------|
| **DDD（ドメイン駆動設計）** | 「何を作るか」を定義 | ビジネスモデルの中核・集約・用語統一 |
| **Clean Architecture** | 「どう作るか」を定義 | レイヤー分離・依存方向・保守性 |

### なぜこの設計を採用するのか

- **テストしやすい**: 各層が独立しているため、単体テストが容易
- **変更に強い**: データベースやフレームワークへの依存を最小化
- **責務が明確**: 「何をどこに書くか」のルールが明確で、複数人開発でも一貫性を維持

---

## 2. レイヤー構成

アプリケーションは5つのレイヤーに分かれています。

```
┌────────────────────────────────────────────────┐
│  HTTP層（Presentation Layer）                   │
│  Controller / FormRequest / Resource            │
│  責務: HTTPリクエスト受付・バリデーション・レスポンス整形 │
└───────────────────┬────────────────────────────┘
                    │ 呼び出し
┌───────────────────▼────────────────────────────┐
│  ユースケース層（Application Layer）             │
│  UseCase                                        │
│  責務: ビジネスフロー全体の制御・トランザクション管理 │
└───────────────────┬────────────────────────────┘
                    │ 呼び出し
┌───────────────────▼────────────────────────────┐
│  サービス層（Service Layer）                     │
│  Service                                        │
│  責務: 横断的なビジネスロジック・外部サービス連携   │
└───────────────────┬────────────────────────────┘
                    │ 呼び出し
┌───────────────────▼────────────────────────────┐
│  リポジトリ層（Repository Layer）                │
│  Repository                                     │
│  責務: データアクセス・Model→Entityへの変換       │
└───────────────────┬────────────────────────────┘
                    │ 呼び出し
┌───────────────────▼────────────────────────────┐
│  インフラ層（Infrastructure Layer）              │
│  Eloquent Model / Database                      │
│  責務: データベースとの実際の通信（ここでのみEloquent使用）│
└────────────────────────────────────────────────┘
```

### 重要なルール: Eloquentの使用制限

Eloquent（LaravelのORM）は **リポジトリ層のみ** で使用します。
上位のレイヤー（UseCase・Service・Controller）にはEloquent Modelを公開しません。
代わりに、すべてのデータは **Entity（エンティティ）** という形で受け渡します。

---

## 3. 各レイヤーの詳細

### 3-1. HTTP層（app/Http/）

HTTPリクエスト・レスポンスに関する処理を担当します。

#### Controller（コントローラー）
- HTTPリクエストを受け取る
- バリデーション済みデータをDTOに変換してUseCaseへ渡す
- UseCaseの結果をResourceで整形してレスポンスを返す
- **ビジネスロジックは一切持たない（薄く保つ）**

```
[HTTPリクエスト] → Controller → UseCase呼び出し → Resource整形 → [HTTPレスポンス]
```

#### FormRequest（バリデーション）
- リクエストパラメータのバリデーションルールを定義
- 不正なリクエストはここで弾く
- バリデーション済みのデータのみがControllerに渡る

#### Resource（レスポンス整形）
- EntityをJSONレスポンス形式に変換
- クライアントに公開するフィールドをここで制御

---

### 3-2. ユースケース層（app/UseCases/）

アプリケーションの「ユースケース（機能）」を実装します。

**1機能 = 1クラス** の原則で、`__invoke()` メソッドに処理を書きます。

| 責務 | 例 |
|------|---|
| 複数のRepositoryを組み合わせる | ユーザー情報取得 + 画像取得 |
| トランザクション制御 | プロフィール更新時のDB更新をまとめる |
| Entityのドメインロジックを呼び出す | `$user->changeProfile(...)` |

---

### 3-3. サービス層（app/Services/）

複数のUseCaseで共通して使う処理をまとめたクラスです。

| サービス | 役割 |
|---------|------|
| `ProfileFieldRateLimitService` | プロフィールフィールドの編集制限チェック |
| `SmsService` | SMS送信（電話番号認証コード） |
| `EmailService` | メール送信 |
| `PushNotificationService` | FCMプッシュ通知送信 |
| `MatchService` | マッチング判定ロジック |

---

### 3-4. リポジトリ層（app/Repositories/）

データベースとのやり取りを担当します。

**重要な責務**:
- Eloquent Modelを使ってデータを取得・保存する（**この層のみEloquentを使用**）
- 取得したEloquent ModelをEntityに変換して返す（`makeByModel()` メソッド）

```
[DB] → Eloquent Model → makeByModel() → Entity → UseCase/Service
```

---

### 3-5. エンティティ層（app/Entities/）

ドメイン（ビジネス）の概念を表すオブジェクトです。

**特徴**:
- ビジネスロジックをEntityの中に実装する
- データベースに依存しない純粋なPHPオブジェクト
- 状態変更はメソッド経由で行う（不変性の確保）

---

## 4. データフロー（HTTPリクエスト〜レスポンス）

プロフィール更新を例に、データがどう流れるかを示します。

```
1. [クライアント] POST /api/profile
        |
        v
2. [FormRequest] バリデーション
   - nickname が100文字以内か
   - industries が存在するIDか
   - など
        |
        v
3. [Controller] DTOへの変換
   - UpdateProfileDto を作成
   - 認証済みUserEntityを取得
        |
        v
4. [UseCase] ビジネスロジックの実行
   - レート制限チェック（60日以内に同じフィールドを変更していないか）
   - Entityのドメインロジック呼び出し: userEntity.changeProfile(...)
   - トランザクション内でデータ保存
        |
        v
5. [Service] 横断処理
   - ProfileFieldRateLimitService でレート制限確認
        |
        v
6. [Repository] データベース操作
   - Eloquent Modelを使ってDB更新
   - 更新後のModelをEntityに変換して返す
        |
        v
7. [Eloquent Model] → Aurora PostgreSQL
        |
        v
8. [Resource] レスポンス整形
   - EntityをJSONに変換
        |
        v
9. [クライアント] JSONレスポンス
```

---

## 5. ドメインモデル（集約・エンティティ）

### 集約（Aggregate）とは

関連するオブジェクトをひとまとめにして、**一貫性を保つ単位** です。
集約の外からは「集約ルート」のみを通じてアクセスします。

### 集約一覧

| 集約ルート | クラス | 含むオブジェクト |
|-----------|-------|----------------|
| **UserEntity** | `app/Entities/ForUser/User/UserEntity.php` | LocationEntity, UserImageEntity, 業種, 都市, 提供スキル, 希望スキル, NG事項 |
| **MatchEntity** | `app/Entities/ForUser/Match/MatchEntity.php` | マッチング情報 |

### UserEntity（集約ルート）の構造

```
UserEntity（ユーザー情報の集約ルート）
├── LocationEntity         … 現在地（緯度・経度）
├── UserImageEntity        … プロフィール画像
├── industries[]           … 業種リスト（IndustryEntity）
├── cities[]               … 活動エリアリスト（CityEntity）
├── offerSkills[]          … 提供できるスキル
├── requestSkills[]        … 相手に望むスキル
└── ngItems[]              … NG事項
```

### Entityのドメインロジック例

```
UserEntity のメソッド:
- changeProfile(...)     → プロフィール変更（ビジネスルールを適用）
- ekycVerified()         → 本人確認済み判定
- getPlan()              → 契約プラン取得（FREE / PREMIUM）
- getAge()               → 年齢計算
```

---

## 6. ForUser / Admin 分離パターン

ユーザー向け機能（ForUser）と管理者向け機能（Admin）を明確に分離しています。

```
app/
├── Dto/
│   ├── ForUser/           … ユーザー向けDTO
│   └── Admin/             … 管理者向けDTO
├── Entities/
│   ├── ForUser/           … ユーザー向けEntity
│   └── Admin/             … 管理者向けEntity
├── Http/
│   ├── Controllers/
│   │   ├── ForUser/       … ユーザー向けController
│   │   └── Admin/         … 管理者向けController
│   ├── Requests/
│   │   ├── ForUser/
│   │   └── Admin/
│   └── Resources/
│       ├── ForUser/
│       └── Admin/
├── Repositories/
│   └── ForUser/           … リポジトリ（主にForUser）
└── UseCases/
    ├── ForUser/           … ユーザー向けUseCase
    └── Admin/             … 管理者向けUseCase
```

---

## 7. 主要コンポーネント一覧

### ディレクトリ構成（src/app/）

```
src/app/
├── Dto/                   … データ転送オブジェクト（Controller→UseCase）
├── Entities/              … ドメインエンティティ（ビジネスロジック保有）
├── Enum/                  … 列挙型（プラン・アクション種別等）
├── Exceptions/            … カスタム例外
├── Http/
│   ├── Controllers/       … HTTPリクエスト処理（薄いController）
│   ├── Requests/          … バリデーション
│   └── Resources/         … レスポンス整形
├── Jobs/                  … バックグラウンドジョブ（SQSで非同期実行）
├── Libs/                  … 外部ライブラリのラッパー
├── Mail/                  … メールクラス
├── Models/                … Eloquent Model（リポジトリ層のみで使用）
├── Providers/             … サービスプロバイダー
├── Repositories/          … データアクセス層（Eloquent使用）
├── Services/              … 横断的サービス
└── UseCases/              … ユースケース（1機能=1クラス）
```

---

## 8. 命名規則

| コンポーネント | 命名パターン | 例 |
|-------------|-----------|---|
| Controller | `{Action}{Model}Controller` | `UpdateUserProfileController` |
| Request | `{Action}{Model}Request` | `UpdateUserProfileRequest` |
| Resource | `{Model}Resource` | `UserResource`, `UpdateUserProfileResource` |
| UseCase | `{Action}UseCase` | `UpdateUserProfileUseCase` |
| Service | `{Domain}Service` | `ProfileFieldRateLimitService` |
| Repository | `{Model}Repository` | `UserRepository` |
| Entity | `{Domain}Entity` | `UserEntity`, `IndustryEntity` |
| DTO | `{Action}Dto` | `UpdateProfileDto` |

---

## 9. 認証方式

| 方式 | ライブラリ | 用途 |
|------|----------|------|
| **APIトークン認証** | Laravel Sanctum | モバイルアプリからのAPI認証 |
| **認証フロー** | 電話番号または メールアドレス + 認証コード | パスワードレス認証 |