# レートリミットとバックオフ

> 「クレデンシャルごとの割り当て量、429エラー時に送信される‘Retry-After’ヘッダー、そして忙しい導入週末でも継続するバックオフループ。」

レートリミットはクレデンシャル単位で設定され、接続単位ではない。1つのAPIキーを使用する10人のユーザーがそのキーの利用枠を共有する。同じサーバー上の異なるAPIキー同士は互いの利用枠に影響しない。

## 429エラーが返す内容

```http title="429 Too Many Requests"
HTTP/1.1 429 Too Many Requests
content-type: application/problem+json
retry-after: 12
x-ratelimit-remaining: 0

{
  "type": "https://api.bludhavenpets.com/errors/rate-limited",
  "title": "Rate Limited",
  "status": 429,
  "detail": "The credential exceeded its window. Retry in 12 seconds.",
  "instance": "/animals"
}
```

| ヘッダー | 意味 |
|---|---|
| `Retry-After` | 次の試行までの待機時間（秒） |
| `X-RateLimit-Remaining` | 現在のウィンドウ内に残っているリクエスト数（ここでは`0`と表示） |

`Retry-After` | これはサーバー側からの返答値です。推測せずにこの値に従ってください。固定時間の待機は時間の無駄になるか、再利用のタイミングを逃す可能性がある。

## 公開されている利用枠

| クレデンシャルクラス | ウィンドウ | リクエスト数 |
|---|---|---|
| POSレジスターキー | 1分間の累計値 | 300 |
| サーバージョブキー | 1分ごと | 120回 |
| パートナーベアラートークン | 1分ごと | 120回 |
| アドオプターセッショントークン | 1分ごと | 60回 |

“429”というエラーコードは最終的な判断基準となる。この表は計画の参考として、ヘッダーに記載されている情報は事実として扱う。

## レジスターが制限に達する理由

販売後に在庫を同期するレジスターは、混雑した土曜日に予算を使い果たしてしまう。3つの習慣によってこの問題を防いでいる。

- 在庫データはトランザクションの終了時に一括で書き込まれる（スキャンごとに1回ではない）。
- `GET /retail/inventory`をタイマーで定期的にポーリングする。画面ごとにポーリングするレジスターは自身のトラフィックを増加させてしまう。
- 動物カタログをキャッシュする。同じ10件のプロフィールを表示する場合は1回のリクエストで済む。

## 効果的なバックオフ処理

`Retry-After`を読み取り、その時間待った後、ランダムなオフセットを加えることで、複数のレジスターが同じ秒に再試行しないようにする。

```javascript title="Node.js"
async function callWithRetry(request, { attempts = 4 } = {}) {
  for (let attempt = 1; attempt <= attempts; attempt += 1) {
    const response = await request();
    if (response.status !== 429) return response;

    const retryAfter = Number(response.headers.get('retry-after') ?? attempt * 2);
    const jitter = Math.floor(Math.random() * 500);
    await new Promise((resolve) => setTimeout(resolve, retryAfter * 1000 + jitter));

    if (attempt === attempts) return response;
  }
}
```

```python title="Python"
import random
import time

import requests


def call_with_retry(request, attempts=4):
    for attempt in range(1, attempts + 1):
        response = request()
        if response.status_code != 429:
            return response
        retry_after = int(response.headers.get("Retry-After", attempt * 2))
        time.sleep(retry_after + random.uniform(0, 0.5))
    return response
```

どちらのループもエラーコード“429”を返すだけであり、エラーを直接報告するわけではない。予算を使い果たした呼び出し元は失敗内容をログに記録する必要がある。

## 書き込みの再試行

429エラーとは、リクエストが実行される前にプラットフォームによって拒否されたことを意味します。`GET`、`PUT`、`DELETE`については再試行が安全です。

`POST`を再試行するには`Idempotency-Key`が必要であり、そうしないと元の書き込みが重複してしまいます。`POST /refunds`についてはヘッダー情報が既に必要なため、同じ理由で他の書き込み処理にもヘッダーを含めて送信する必要があります。

## サンドボックスの役割

サンドボックスゲートウェイはクォータ制限を適用しません。すべてのリクエストに応答するため、読者はカウンターを確認することなくコンソールを確認できます。`429`のレスポンスは契約書に記載されており、本番環境のゲートウェイがそれを返します。

自己の処理速度を制御するサンドボックスは「バックオフ」（待機処理）に関する知識を提供しないため、2つのゲートウェイは意図的に異なる動作をします。

## 関連ガイド

- [エラーと問題の詳細](https://pvega62.github.io/software/ja/docs/platform-api/errors.md) – これらの再試行処理が従うステータステーブル
- [ページング](https://pvega62.github.io/software/ja/docs/platform-api/pagination.md) – 初回の429エラーの一般的な原因はページング処理の誤りです。
- [テストリクエスト](https://pvega62.github.io/software/ja/docs/platform-api/test-requests.md) – 3つのターゲットとそれぞれが実施する処理内容
