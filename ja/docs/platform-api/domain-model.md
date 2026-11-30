# Blüdhaven Petsのドメインモデル

> 「Blüdhaven Petsにおけるコアエンティティ間の関係性、法的なマイクロチップ追跡システム、獣医検疫処理、およびエンティティのライフサイクルについて。」

Blüdhaven Petsプラットフォームは、3つの実店舗およびオンラインの里親募集カタログを通じて、ペットの受け入れ、法的な市町村ライセンスの発行、獣医による健康診断、在庫管理を一元的に行っています。

:::note[アーキテクチャの概要]

本ドキュメントでは、Blüdhaven Pets OpenAPI 3.1契約の背後にあるビジネスロジック、ステートマシン、および規制要件について説明しています。

:::

## コアエンティティ

**Diagram**

```mermaid
flowchart TD
    Branch["Retail Branch"] --> Animal["Animal"]
    Animal <--> Health["Health Record"]
    Animal <--> Hold["Adoption Hold"]
    Animal --> Inventory["Inventory"]
    Hold --> Applicant["Applicant"]
```

**ASCII**

```text
                      +-------------------+
                      |   Retail Branch   |
                      +-------------------+
                                |
                                v
+------------------+     +-------------------+     +--------------------+
|  Health Record   |<--->|       Animal      |<--->|   Adoption Hold    |
+------------------+     +-------------------+     +--------------------+
                                |                            |
                                v                            v
                         +-------------------+     +--------------------+
                         |     Inventory     |     |     Applicant      |
                         +-------------------+     +--------------------+
```

### ブランチ

Blüdhavenをサポートする施設は3つあり、これらの施設の識別子は`BranchId`というエンム（enum）で表されています。すべての受け入れ記録、里親候補者の情報、供給注文にはこの識別子が使用されます。

| フィールド | 型 | 制約 | 説明 |
|---|---|---|---|
| `id` | string | `BranchId` enum | `loc_harbor_04`, `loc_downtown_01`, or `loc_westend_08`. |
| `name` | 文字列 | - | 施設の商号 |
| `kind` | 文字列 | エンム | `intake`、`retail`、または`transitional` |
| `city` | 文字列 | - | その施設がサービスを提供する自治体。|
| `address` | 文字列 | - | 顧客が訪問する際の住所。|
| `phone` | 文字列 | `+1` 国家コード | フロントデスクの電話番号。|
| `services` | 文字列の配列 | フリーテキスト | 預約可能なサービス（例：`spay-neuter`など）。|

### 動物

個々のペットが自治体の受け入れ、獣医ケア、そして里親募集の過程を追跡するための中央管理システム。

| フィールド | 型 | 制約 | 説明 |
|---|---|---|---|
| `id` | 文字列 | プレフィックス `pet_` | ユニークなプラットフォーム識別子。|
| `name` | 文字列 | 最大60文字 | 付与されたペットの名前。|
| `species` | 文字列 | 列挙型 | 使用可能な値：`dog`、`cat`、`rabbit`、`bird`、`small_mammal`。|
| `breed` | 文字列 | 最大100文字 | 主に認識されている品種または雑種。|
| `age_months` | 整数 | 0以上 | 受け入れ時の月齢（整数）。|
| `sex` | 文字列 | 列挙型 | `male` または `female`。|
| `weight_kg` | 数値 | 浮動小数点数 | 最後の健康診断時の体重（キログラム）。|
| `microchip_id` | 文字列 | 正確に15桁 | ISO 11784および11785規格に準拠したマイクロチップ識別子。|
| `status` | 文字列 | 列挙型 | ステートマシンの状態。|
| `intake_branch_id` | 文字列 | `BranchId` 列挙型 | [Branch](#ブランチ)に記載されている3つの施設のうちの出身施設。|
| `intake_date` | 文字列（日付） | ISO 8601 | 公式な引き渡しまたは救出のタイムスタンプ。|
| `adoption_fee_cents` | 整数 | セント | 配置料。Harbor支店では犬1匹につき15,000セント（150ドル）が請求されます。|
| `temperament_tags` | 文字列の配列 | フリーテキスト | 養子募集時のフィルター条件となる特徴（例：`good-with-cats`）。|
| `health_record` | オブジェクト | `AnimalHealthRecord` | 動物の詳細な臨床記録。|
| `photo_urls` | URIの配列 | 絶対URL | メディアホストから提供されるギャラリー画像のURL。|

### 健康記録

臨床評価結果、法的な予防接種記録、および義務的な検疫手続きの進捗状況が保存されています。

| フィールド | 型 | 制約 | 説明 |
|---|---|---|---|
| `rabies_tag_number` | 文字列 | フォーマット `RB-YYYY-XXXX` | 犬狂病予防接種のための市の必要な証明書コード。 |
| `rabies_expiration_date` | 文字列（日付） | ISO 8601形式、必須 | 犬狂病証明書の有効期限。期限切れの場合は手続きが停止される。 |
| `spay_neuter_certified` | ブール値 | 必須 | 市の規則における引き取り手続き完了の法的要件。 |
| `quarantine_release_date` | 文字列（日時） | 空値可 | 咬傷や受け入れのケースにおいて、14日間の観察期間が義務付けられている。 |
| `veterinarian_license` | 文字列 | フォーマット `DVM-XXXXX` | 証明を行う医師の州のライセンス番号。 |
| `last_exam_date` | 文字列（日付） | ISO 8601形式 | 最終的な臨床検査の日付。 |

### 引き取り保留

対面面接および身元調査の期間中、対象者を確保するための独占的な予約。

| フィールド | 型 | 制約 | 説明 |
|---|---|---|---|
| `id` | 文字列 | プレフィックス `hld_` | 独一のホールド記録識別子。 |
| `animal_id` | 文字列 | 外キー | 参照対象の動物。 |
| `applicant_id` | 文字列 | プレフィックス `usr_` | 参考となる採用者プロフィール。|
| `branch_id` | 文字列 | 外部キー | 面接が行われるブランチ。|
| `expires_at` | 文字列（日時） | ISO 8601 | 作成後30分で有効期限が切れる。|
| `seconds_remaining` | 整数 | 計算値 | リードルートが返すカウントダウン値。これによりクライアントはタイムスタンプを解析する必要がない。|
| `status` | 文字列 | 列挙型 | 状態は `ACTIVE`、`EXPIRED`、`RELEASED`、または `CONVERTED` になり得る。|

---

## 動物の状態ライフサイクル

すべての動物は厳格な状態機械を通過する。未登録または未認証の状態では `422 Unprocessable Content` に戻る。

**Diagram**

```mermaid
flowchart TD
    Intake["INTAKE"] --> Vet["VET_CLEARANCE"]
    Vet -->|Passes exam and rabies log| Available["AVAILABLE"]
    Vet -->|Fails quarantine or illness| Quarantine["MEDICAL_QUARANTINE"]
    Quarantine -->|Cured and certified| Available
    Available --> Reserved["RESERVED_HOLD"]
    Reserved -->|Adoption fee paid and license filed| Adopted["ADOPTED"]
    Reserved -->|30-min TTL expires or cancelled| Available
```

**ASCII**

```text
[INTAKE]
   │
   ▼
[VET_CLEARANCE] ──(Fails quarantine / illness)──► [MEDICAL_QUARANTINE]
   │                                                     │
   │ (Passes exam & rabies log)                          │ (Cured & certified)
   ▼                                                     │
[AVAILABLE] ◄────────────────────────────────────────────┘
   │
   ▼
[RESERVED_HOLD] ──(30-min TTL expires / cancelled)──► [AVAILABLE]
   │
   │ (Adoption fee paid & license filed)
   ▼
[ADOPTED]
```

### ライフサイクルの状態

- `INTAKE`：市立シェルターや迷子動物の救助により収容された動物。カタログでの表示はオフ。
- `VET_CLEARANCE`：臨床検査および法的なマイクロチップ装着中の動物。
- `MEDICAL_QUARANTINE`：感染症や咬傷の疑いがあるため隔離されている動物。クライアントはその記録を閲覧または入手できない。
- `AVAILABLE`：免許を持つ獣医師によって検査を受け、`spay_neuter_certified: true` の状態になった動物。ウェブカタログおよび小売店舗で表示される。
- `RESERVED_HOLD`：店舗スタッフまたはクライアントアプリによって作成される、30分間の予約ロック。二重予約を防ぐためのものです。
- `ADOPTED`：市のペットライセンス料金の支払いが完了し、マイクロチップ情報が登録システムに移行されたことを意味します。

---

## 規制および自治体の遵守事項

1. **Atomic hold placement**とは、ターゲットとなるアニマルが`POST /adoptions/holds`をロックレコードに書き込む前に`status: "AVAILABLE"`を保持しているかをチェックする処理です。
2. **競合への対応**：その動物に対してすでにアクティブな保留が存在する場合、RFC 9457 の `ProblemDetails` を使用して HTTP `409 Conflict` を返します。
3. **自動期限切れ処理**：申請者が1,800秒以内に支払いを行わない場合、その動物のステータスは`AVAILABLE`に戻されます。`adoption.hold.expired`のWebhookがパートナー側に送信されます。

---

## 規制および自治体のコンプライアンス

ブリュードヘイブン市の動物に関する条例では、3つの変更不可能な制約が定められている：

1. **完全な制限**により、`spay_neuter_certified: true`の検証を受けていない動物は`AVAILABLE`または`ADOPTED`の状態に入ることができません。
2. **法定マイクロチップのフォーマット**では、`microchip_id`はISO規格に準拠し、正確に15桁の数字で構成されている必要があります。
3. **狂犬病予防タグの有効化**により、12週齢を超えた犬および猫は`VET_CLEARANCE`を出発する前に有効な`rabies_tag_number`を記録する必要があります。

実店舗の顧客とオンラインの申込者が、同時に同じ動物を予約しようとしてしまうという競合状態を防ぐために：
