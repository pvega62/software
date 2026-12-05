# Stripe APIの紹介

> 「Stripe APIについて学びましょう。お金の移動、リクエストの認証、バージョン管理、エラーレポートの方法などを解説します。」

Stripe APIは、顧客間、お客様のプラットフォーム、および銀行口座間でお金をやり取りします。このリファレンスに記載されているすべてのエンドポイントは、共通のオブジェクトセットを使用して動作します。初めてリクエストを送信する前に、このページを必ず読んでください。

すべてのエンドポイントは同じ基本アドレス（`https://api.stripe.com`）を使用します。

## 支払いオブジェクトモデル

支払い処理には5つのオブジェクトが関与します。チェックアウトから銀行口座までの流れをこれらのオブジェクトを追ってください。各オブジェクトは処理の段階を記録しているため、後で全体の処理経路を監査できます。

| オブジェクト | IDプレフィックス | 機能 |
|---|---|---|
| `Customer` | `cus_` | 支払人情報、保存された支払い方法、請求履歴を格納します（一度限りの支払いでは省略可能）。 |
| `PaymentIntent` | `pi_` | 支払いの試みを追跡します。支払額、通貨、現在の状態が含まれます。 |
| `Charge` | `ch_` | 支払い方法ごとのお金の移動を記録します。正常に処理された場合、1つのChargeが生成されます。 |
| `BalanceTransaction` | `txn_` | Charge、返金、または支払いによる残高の変動（手数料も含む）を記録します。 |
| `Payout` | `po_` | 支払い予定日に決済された残高をお客様の銀行口座に振り込みます。|

```mermaid
flowchart TD
    A["顧客"] -->|"支払い方法"| B["PaymentIntent"]
    B -->|"確認する"| C["請求する"]
    C -->|"総額"| D["残高"]
    C -->|"手数料"| E["残高取引"]
    E -.->|"純額"| D
    D -->|"支払い"| F["銀行口座"]
```

支払いは「インテント（Intent）」として開始されます。「PaymentIntent」は支払い金額とステータスを記録し、支払い方法が確認するまでその状態が維持されます。確認が完了すると「Charge」が生成され、資金が移動します。その後、「BalanceTransaction」が総額、Stripeの手数料、および純額を記録します。決済された資金は残高に反映され、「Payout」を通じて銀行口座に振り込まれます。

[Stripeにおける資金の流れ](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/money-flow.md)では、拒否処理、返金、紛争などを含む各段階を具体的な例を交えて説明しています。

## 用語規約

リクエストとレスポンスの内容はプラットフォーム全体で統一された規則に従います。このリファレンスに記載されているコードサンプルもこれらの規則に基づいています。

| 用語 | 規則 | 例 |
|---|---|---|
| 金額 | 最小通貨単位で表される整数。小数は使用しない。| `2120`はUSDで21.20ドルを請求します。|
| タイムスタンプ | UTC時間（秒単位） | `1754447247` |
| 通貨 | 小文字のISO 4217コード | `usd`, `eur`, `jpy` |
| フィールド名 | `snake_case` | `payment_method_types` |
| オブジェクトの種類 | すべてのレスポンスでは、その種類が`object`に繰り返し記載されている。 | `"object": "payment_intent"` |
| ナルレブリティ（Nullability）| 設定されていない、または空のフィールドは`null`を返します。フィールド自体はそのまま残ります。 | `"customer": null` |

:::note
JPYのような小数点以下がない通貨では、金額は整数として扱われます。`1000`では¥1,000が請求され、¥10.00ではありません。
:::

## 認証の概要

すべてのリクエストに秘密APIキーを含めて送信します。これはBasic認証で、パスワードは空のままです。テスト用のキーは`sk_test_`で始まり、本番用のキーは`sk_live_`で始まります。秘密キーにはアカウントの全権限が付与されるため、サーバーコードからのみ送信してください。

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:"
```

[認証とキー管理](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/authentication.md)では、制限付きキーやキーのローテーションについて説明しています。また、キーを外部に漏らさずに保存する方法も紹介しています。

## テストモードと本番モード

各アカウントには2つの独立した環境があります。テストモードで作成されたデータは実際のお金を動かしません。

| モード（Mode）| キープレフィックス（Key Prefix）| データ（Data）| 使用目的（Use for）|
|---|---|---|---|
| テスト（Test）| `sk_test_`| 本番データとは別のデータ| 開発、自動化テスト、デモ|
| 本番（Live）| `sk_live_`| 実際の請求と支払い| 本番環境|

テストモードでは、カード番号が特定の結果にマッピングされます（例：カードの拒否処理や認証失敗など）。[テストモードとテスト用カード](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/test-mode.md)には、このドキュメントで使用されているカードの一覧が記載されています。

## エラーの概要

エラー発生時には、安定した状態を示す`type`と人間が読み取り可能なエラーメッセージを含む`message`を持つJSONというエンベロープが返されます。`code`および`param`には、エラーの原因に関する詳細情報が記載されています。

```json
{
  "error": {
    "code": "parameter_invalid_integer",
    "doc_url": "https://stripe.com/docs/error-codes/parameter-invalid-integer",
    "message": "Invalid integer: 21.20",
    "param": "amount",
    "type": "invalid_request_error"
  }
}
```

| HTTP 状態 | エラータイプ | 一般的な原因 |
|---|---|---|
| `400` | `invalid_request_error` | パラメータが欠落している、形式が不正確です、または範囲外です。 |
| `401` | `invalid_request_error` | キーが欠落している、無効になっている、または別のアカウントに属している。 |
| `402` | `card_error` | 発行者が請求を拒否した。 |
| `403` | `invalid_request_error` | このリソースに対するアクセス権限が不足している。 |
| `404` | `invalid_request_error` | このモードでは該当するオブジェクトが存在しない。 |
| `429` | `rate_limit_error` | キーの使用頻度が制限値を超えている。 |

[エラーと再試行](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/errors.md)では、各エラータイプに対応する復旧手順が記載されており、どのようなエラーが安全に再試行可能かが説明されている。

## APIバージョン

StripeはアカウントにAPIバージョンを固定します。`Stripe-Version`ヘッダーがないリクエストはその固定されたバージョンが使用されるため、サーバーのアップグレードによってもレスポンスの形式が変更されることはありません。変更をテストする際には、リクエストごとにバージョンを指定する必要があります。

```bash
curl https://api.stripe.com/v1/balance \
  -u "$STRIPE_SECRET_KEY:" \
  -H "Stripe-Version: 2024-06-20"
```

[APIバージョニングとアップグレード](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/versioning.md)では、APIバージョンの管理方法やアップグレードの手順が説明されており、バージョン固定が何を保護するのかも解説されている。

## 再試行を安全に行うための「単純性（idempotency）」の活用

ネットワークのタイムアウトにより、Stripeがリクエストを処理したかどうかが不明確になる場合は、各`POST`のリクエストに`Idempotency-Key`ヘッダーを送信し、再試行時にも同じキーを使用してください。そうすることでStripeは二重に請求するのではなく、元の結果を返します。

[イデンポテントなリクエスト](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/idempotency.md)では、キーの選び方とStripeが結果をどれくらい保存するかについて説明しています。また、新しいパラメーターを伴って同じキーを再利用した際に発生するエラーについても扱っています。

## 次のステップ（Next Steps）

- **概念（Concepts）**：これらのページでは、すべてのエンドポイントに共通する動作原理について説明しています。ここからご覧ください。
- **クイックスタート。** [カード決済を受け付ける](https://pvega62.github.io/software/ja/docs/stripe-api/quickstart/accept-a-payment.md) および [決済ウェブフックを処理する](https://pvega62.github.io/software/ja/docs/stripe-api/quickstart/handle-webhooks.md) ことで、これらの概念に基づいた実用的なインテグレーションを構築します。
- **エンドポイント参照。** バランス（balance）、支払い意図（payment intent）、および返金処理（refund）に関する情報は、各ページで1つのエンドポイントごとに記載されており、パラメータ、レスポンス属性、およびエラー例が含まれています。
- **ガイド：** [Postmanを使用してStripe APIに接続する方法](https://pvega62.github.io/software/ja/docs/stripe-api/using-postman.md)では、コードを書かずに認証済みのリクエストを設定できます。

## 次のステップ

- オブジェクトのライフサイクルにおける「Stripeを通じたマネーの流れ」（[お金の流れ方](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/money-flow.md)）
- [認証とキー管理](https://www.example.com/authentication-and-key-management/)0最初のキーに関する情報（例：生成方法や設定手順など）
- エンドツーエンドのフローにおいて、[カード支払いを受け入れます](https://pvega62.github.io/software/ja/docs/stripe-api/quickstart/accept-a-payment.md)。
- 統合の強化のために、[イデンプotentなリクエスト](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/idempotency.md)および[エラーと再試行](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/errors.md)を実施する。
