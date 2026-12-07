# Growith（社内評価システム）

社員の四半期評価・年度末の業績評価・評価点数・グレード（Ⅰ〜Ⅵ）・昇格／降格を管理する Web システムです（進級制作II）。
評価者（所属長）が申請し、管理者（人事総務部）が承認する流れを、ひとつのシステムで扱います。

- サービスイン予定：2027年3月
- 利用者：約1,000人（社内ネットワークからのみ利用）

> この README は設計資料（基本設計 機能一覧 v1.1、API仕様 v1.2、データ定義書 修正版 v1.3、AWS構成まとめ v1.2）をもとにした下書きです。「（要決定）」の箇所は班で決めてから書き換えてください。

---

## 目次

1. [主な機能](#主な機能)
2. [利用者とロール](#利用者とロール)
3. [技術構成](#技術構成)
4. [システム構成](#システム構成)
5. [ディレクトリ構成](#ディレクトリ構成)
6. [開発環境のセットアップ](#開発環境のセットアップ)
7. [設定（環境変数）](#設定環境変数)
8. [API](#api)
9. [データベース](#データベース)
10. [開発のルール](#開発のルール)
11. [未決事項](#未決事項)
12. [関連資料](#関連資料)

---

## 主な機能

| ID | 機能 | 内容 |
|---|---|---|
| F01 | 認証・権限管理 | Amazon Cognito による SSO（OpenID Connect）。ロール別のメニュー制御、権限の付与・削除 |
| F02 | 組織・社員・人事異動管理 | 部署・所属・役職・社員のマスタ管理。人事システムから社員・異動を API で取り込み、反映日つきの行で自動的に切り替え。休職・復職の登録 |
| F03 | 社員情報・経歴管理 | 社員情報の照会、保有資格の代理申請（証明書アップロード）、工程別の業務経験・役職経験の登録、中途採用者の経歴申請 |
| F04 | 四半期申請 | 申請期間の管理（Q1＝2〜4月、Q2＝5〜7月、Q3＝8〜10月、Q4＝11〜1月）、四半期の業務成果申請、申請状況の照会 |
| F05 | 年度末業績評価 | 3月中（3/1〜3/31）の年度末申請。Q1〜Q4 の平均から業績評価 A〜E を自動で決定。休職中の四半期は C に固定 |
| F06 | 評価者推薦 | 加点推薦・昇格推薦・飛び級推薦の登録と承認 |
| F07 | 評価点数管理 | 初期点の算出、年度末申請の承認時に加点、点数と内訳の照会（点数はグレード上限で止めない） |
| F08 | 昇格・降格管理 | 年度末申請の画面で自動判定 → 評価者が確認して申請 → 管理者が承認、承認日にグレードへ反映 |
| F09 | データ出力・履歴 | 評価 CSV 出力（1人1行・BOM付き UTF-8）、評価履歴の参照 |
| F10 | 共通機能 | コメント付きの差戻し、操作ログ、期限・承認待ちの通知 |

一斉処理のバッチは持ちません。異動の切り替えは期間つきの行、昇降格の判定は画面を開いたとき、加点は年度末申請の承認時に行います。

## 利用者とロール

| ロール | 主な操作 |
|---|---|
| 評価者（所属長：グループリーダー以上） | 担当の所属員の四半期評価・年度末申請・推薦・資格の代理申請 |
| 被評価者（所属員） | 自分の評価結果・点数・履歴の参照、中途採用者の経歴申請 |
| 管理者（人事総務部） | 申請の承認・差戻し、権限付与、社員・マスタ管理、人事システム連携、CSV 出力 |

所属長は評価者と被評価者の両方のロールを持ちます。すべての API でロールと「対象社員の範囲」をサーバー側で確認します。

## 技術構成

| 区分 | 使うもの |
|---|---|
| 言語・フレームワーク | Java / Spring Boot（Spring MVC・Spring Security・Spring Data JPA） |
| 画面 | Thymeleaf ＋ JavaScript（画面から `/api` 以下の REST API を呼ぶ） |
| 認証 | Amazon Cognito ユーザープール（OIDC）＋ Spring Security `oauth2Login` |
| データベース | MySQL（本番は Amazon RDS for MySQL） |
| 実行環境 | Amazon EC2（本番・サンドボックス）、Docker Compose（ローカル開発） |
| ビルド | Gradle または Maven（要決定） |
| Java のバージョン | （要決定。例：Java 21） |

## システム構成

```
 社内ネットワーク
   │ HTTPS
   ▼
 ┌──────────── AWS ────────────┐
 │  EC2（Spring Boot）           │──── Amazon Cognito（SSO / OIDC）
 │      │                        │
 │      ▼                        │
 │  RDS for MySQL                │
 └───────────────────────────────┘
        │ API（社員・人事異動の取込）
        ▼
   既存の人事システム（開発・デモではモック）
```

| 環境 | 構成 |
|---|---|
| 本番 | EC2 ＋ RDS for MySQL ＋ Cognito。社内ネットワークからのみ接続 |
| 開発・デモ（サンドボックス） | 本番と同じ構成を AWS のサンドボックスに作る。Cognito のユーザープールは本番と別。人事システムはモック |
| ローカル | Docker Compose（アプリ ＋ MySQL）。ログインの代わりの仕組みは要決定 |

構成図：`docs/architecture/システム構成図_v1.2_20261125.png`

## ディレクトリ構成

（案。パッケージ構成は詳細設計 A-1 で確定させる）

```
.
├── README.md
├── docker-compose.yml           # ローカル用（app ＋ mysql）
├── build.gradle                 # または pom.xml
├── docs/                        # 設計資料（構成図・画面設計書・API仕様・データ定義など）
├── db/
│   ├── schema/                  # テーブル作成の SQL（データ定義書 v1.3）
│   └── seed/                    # 初期データ（グレード・資格・業務領域・昇格要件・テスト用社員）
├── hr-mock/                     # 人事システムのモック API（HR-01・HR-02）
└── src/
    ├── main/
    │   ├── java/.../evaluation/
    │   │   ├── controller/      # 画面と REST API（/api）
    │   │   ├── service/         # 業務ロジック（点数計算・昇降格判定・承認など）
    │   │   ├── repository/      # DB アクセス
    │   │   ├── entity/          # テーブルに対応するクラス
    │   │   ├── dto/             # API の要求・応答
    │   │   ├── security/        # Cognito 連携・認可
    │   │   └── integration/     # 人事システム連携
    │   └── resources/
    │       ├── templates/       # Thymeleaf
    │       ├── static/          # CSS・JavaScript
    │       └── application.yml
    └── test/
```

## 開発環境のセットアップ

### 必要なもの

- JDK（バージョンは要決定）
- Docker / Docker Compose
- Git

### ローカルで動かす

```bash
# 1. 取得
git clone <このリポジトリのURL>
cd <リポジトリ名>

# 2. 環境変数ファイルを作る（値は班の共有場所から。Git には入れない）
cp .env.example .env

# 3. MySQL を起動（初回は db/schema と db/seed が流れる）
docker compose up -d db

# 4. アプリを起動
./gradlew bootRun        # Maven の場合は ./mvnw spring-boot:run

# 5. ブラウザで開く
#    http://localhost:8080
```

### テストを実行する

```bash
./gradlew test           # Maven の場合は ./mvnw test
```

テストの観点は `docs/detailed-design/テスト観点_v1.2_20261125.xlsx` を参照してください。とくに点数計算・昇降格判定・状態遷移・権限の境界値を確認します。

### サンドボックス（AWS）で動かす

- デモの前に EC2・RDS を起動して動作を確認する（停止すると URL・IP が変わることがある）
- 使わないときは止める（クレジットに上限がある。RDS は止めても7日で自動起動する）
- テスト用ユーザー（社員番号）は Cognito のサンドボックス用ユーザープールに入れる

## 設定（環境変数）

| 変数名（案） | 内容 |
|---|---|
| `DB_URL` / `DB_USERNAME` / `DB_PASSWORD` | MySQL の接続先 |
| `COGNITO_ISSUER_URI` | Cognito ユーザープールの発行者 URL |
| `COGNITO_CLIENT_ID` / `COGNITO_CLIENT_SECRET` | Cognito のアプリクライアント |
| `HR_API_BASE_URL` / `HR_API_KEY` | 人事システム API（開発ではモック）の接続先と API キー（仮） |

パスワードやキーはリポジトリに入れないでください。`.env` は `.gitignore` に入れます。

## API

- 形式：JSON（UTF-8）。日付は `YYYY-MM-DD`、日時は ISO 8601
- 認証：Cognito でログインしたセッション（API-01：`/oauth2/authorization/cognito`）
- エラー：`400` 入力不正／`401` 未ログイン／`403` 権限なし・範囲外／`404` データなし／`409` 状態・期間・重複
- 申請の状態：`not_started` → `draft` → `pending` → `approved`／`remanded`

| 区分 | 主な API |
|---|---|
| 認証 | `GET /oauth2/authorization/cognito`、`POST /api/auth/logout`、`GET /api/me` |
| 社員・マスタ | `/api/employees`、`/api/departments`、`/api/affiliations`、`/api/positions`、`/api/leaves`、`PUT /api/employees/{id}/roles` |
| 人事システム連携 | `POST /api/hr-sync`（手動取込）、`GET /api/hr-sync`、`GET /api/transfers` |
| 四半期評価・推薦 | `GET /api/evaluator/members`、`/api/quarterly-evaluations/{employeeId}/{periodId}`、`POST /api/recommendations` |
| 年度末評価 | `/api/annual-evaluations/{employeeId}/{fiscalYear}` |
| 資格・経歴 | `POST /api/qualification-requests`、`POST /api/career-requests` |
| 承認 | `GET /api/approvals`、`POST /api/approvals/{type}/{id}/approve`、`.../remand` |
| 履歴・通知 | `GET /api/history`、`/api/notifications` |
| 期間・CSV・ログ | `/api/periods/{fiscalYear}`、`/api/holidays`、`GET /api/exports/evaluations.csv`、`GET /api/audit-logs` |

詳細は `docs/detailed-design/API仕様_v1.2_20261125.xlsx` を参照してください。

## データベース

データ定義書 修正版 v1.3 の表を作ります（35表のうち `Year_end_runs`・`Year_end_run_results` は削除のため作らない）。

| 区分 | 主な表 |
|---|---|
| 社員・組織 | `Employee`、`Department`、`Affiliation`、`Position`、`Position_history`、`Employee_affiliations`、`Employee_leaves`、`Evaluator_assignments` |
| 権限 | `Role`、`Permission`、`Role_permissions`、`Employee_roles` |
| 評価 | `Evaluation_periods`、`Quarterly_evaluations`、`Employee_evaluations`、`Approval_histories`、`Company_holidays` |
| 点数・グレード | `Grades`、`Score_transactions`、`Recommendations`、`Employee_grade_histories`、`Grade_change_requests` |
| 資格・経験 | `Qualifications`、`Employee_qualifications`、`Work_domains`、`Employee_work_experiences` |
| 昇格要件 | `Promotion_requirements`、`Promotion_qualification_requirements`、`Promotion_experience_requirements` |
| 連携・その他 | `Transfer_requests`、`Hr_sync_runs`、`Notifications`、`Audit_logs` |

所属・役職・ロール・評価担当は「開始日・終了日」つきの行で持ち、今日の値は `開始日 <= 今日 かつ（終了日が null または 今日 <= 終了日）` で取ります。

## 開発のルール

（案。詳細設計 G-3 で確定させる）

- ブランチ：`main`（動く状態を保つ）／作業は `feature/<機能ID>-<内容>`（例：`feature/F04-quarterly-apply`）
- `main` への反映はプルリクエストで、1人以上のレビューを受けてから
- コミットメッセージは「何を・なぜ」を日本語で短く
- 権限のチェックは画面でボタンを隠すだけにせず、必ずサーバー側でも行う

## 未決事項

- 業績評価の平均の丸め方（例：3.5 は B か C か）
- 人事システム API の中身（項目・認証）と取得の頻度（案：1日1回＋管理者の手動）
- 取り込んだ社員の評価者・ロールを自動で決めるか手動にするか
- 社内 IdP の種類（SAML か OIDC か）と Cognito へのつなぎ方
- サンドボックスで Cognito が使えるか、ローカルでのログインの代わりの仕組み
- 社内ネットワークと AWS のつなぎ方（VPN など）、EC2・RDS の大きさ、バックアップの日数、稼働時間
- 評価履歴の保持年数、退職者データの扱い

## 関連資料

| 資料 | 版 |
|---|---|
| 基本設計 機能一覧 | v1.1（2026-11-25） |
| 画面設計書 | v1.2（2026-11-25） |
| API仕様 | v1.2（2026-11-25） |
| データ定義書 | 修正版 v1.3（2026-12-04） |
| AWS構成まとめ・システム構成図 | v1.2（2026-11-25） |
| CSV出力仕様 | v1.1（2026-11-23） |
| テスト観点 | v1.2（2026-11-25） |
