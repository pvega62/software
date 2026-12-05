# 米国外でSweepyの結果を信頼できますか？

> ロンドン、ラゴス、またはサンフランシスコ・デ・マコリスにスウィープを向け、その結果を信頼する前に、エンジンが何をスキップし、誤読し、または一切受信しないかを確認してください。

Sweepyは世界中のどこかの場所を読み取ります。このページでは、スウィープをローカル市場に向ける設定と、信頼できる範囲を制限する条件について説明します。

Alexのガイドはニューヨークに留まっています。検索がロンドン、ベルリン、ラゴス、サンパウロ、または米国外の他のどこかにある場合は、このページをお読みください。

## 海外で初めてスウィープを行う前のチェックリスト

各デフォルト値と各タイプを[プロファイル設定リファレンス](https://pvega62.github.io/software/ja/docs/sweepy/reference/configuration-reference.md)で確認してください。

| 設定 | 例 | 変更内容 |
|:--------|:--------|:----------------|
| `search.country` | `"GB"` | Indeedサイト、シードライン、国ゲート、およびタイトル言語 |
| `search.location` | `"London, UK"` | `country`が未指定の場合に都市と国を決定する |
| `search.radius_km` | `40` | 距離。チェックアウトには米国専用の郵便表が含まれる |
| `search.min_salary` | `45000` | フロア。プロフィール国の通貨で読み取られる |
| `search.locale` | `"en-GB"` | ローカルの職種名、または英語の標準形 |
| `sources.locale_boards.enabled` | `true` | 当該国の全国ボード、デフォルトではオフ |
| `export.timezone` | `"Europe/London"` | レポートファイル名のタイムスタンプ |

すべて7つを設定する短いプロフィール：

```yaml title="profiles/london.yaml"
name: "Martha Jones"
search:
  titles: ["Account Executive", "Sales Manager"]
  country: GB
  location: "London, UK"
  radius_km: 40
  min_salary: 45000
  locale: "en-GB"
  sectors: ["41"]
sources:
  locale_boards:
    enabled: true
export:
  timezone: "Europe/London"
```

## 国別ルーティング

自分の国以外の国を記載した投稿は、職場がどこであってもマッチしない。ニューヨークのプロフィールは`Toronto, Canada (Remote)`と`Remote - EMEA`の受信を停止する。

- **証拠が曖昧な名称を決定する。** `Berlin, CT`、`Hamburg, PA`、`Toronto, OH`はアメリカのままとなる。`Berlin, Germany`と`Toronto, Canada`は海外を解決する。
- **空の国名ではゲートがオフのままとなる。** `location: London`はLondon, OntarioとLondon, Englandを同じ頻度でマッチさせるため、Sweepyはすべての投稿を保持し、アメリカのIndeedサイトにクエリを送信する。`London, UK`を記入するか`country: GB`を設定すると、ログにその修正内容が出力される。
- **`unknown_location`が判読不能なものを決定する。** デフォルトの`keep`は、Sweepyが場所を解析できない投稿を保持する。`drop`はそれを破棄する。
- **国名はコードの代わりに使用できる。** `country: "United Kingdom"`は`GB`に到達する。

## 国別のボードカバレッジ

| ソース | アメリカ合衆国外へのリーチ |
|:-------|:-------------------------------|
| Indeed, through JobSpy | 252カ国中71カ国向けの国別サイト |
| Glassdoor, ZipRecruiter | 米国のみ。海外を一括スキャンすると両方をスキップする |
| Adzuna | 1つの無料クレデンシャルで19カ国 |
| USAJobs | 米国のみ |
| Jooble, Findwork | 任意の国 |
| ネイティブATSリーダー | 検証済みWorkdayシード36件に加え、他の9つのリーダー上の国タグ付きシード |
| Computrabajo | ラテンアメリカ18カ国 |
| 国別ボード | オーストラリアの州ボード2つを含む、15カ国のボード21件 |

Indeed経由がない国はIndeed、Glassdoor、ZipRecruiterを失います。このスキャンは空の市場と報告する代わりに、そのギャップを`skipped_sources`に記録します。ドミニカ共和国、ラオス、マリ、ロシアはIndeedサイトを持たず、他に177カ国も同様です。

19カ国以外では、SweepyはAdzunaをスキップして`no site for NG`を記録する。米国インデックスにフォールバックすることはない。

## 通貨

Sweepyはあなたの国の通貨で`search.min_salary`を読み取ります。Sweepyは為替レートを含みません。なぜならバンドルされたレートは古くなり、その後実際の求人を隠してしまうからです。別の通貨で価格設定された求人投稿は、下限をそのまま通過します。

ペイパーサーはボードよりも少ない形式を受け付けます：

| 投稿テキスト | Sweepyが保存する内容 |
|---|---|
| `$85,000 - $110,000 a year` | `85000 USD` / `110000 USD` |
| `€45,000 - €55,000 a year` | `45000 EUR` / `55000 EUR` |
| `£45,000 - £55,000 a year` | `45000 GBP` / `55000 GBP` |
| `AED 18,000 - 25,000 per month` | `18000 USD` / `25000 USD` |
| `KES 560,000 - 720,000 per year` | `560000 USD` / `720000 USD` |
| `S$ 5,000 - 7,000 per month` | `5000 USD` / `7000 USD` |
| `R 45 000 - R 60 000 per month` | 全く支払いなし |
| `R$ 8.000 - R$ 12.000 por mes` | 全く支払いなし |
| `45.000 € - 55.000 €` | 全く支払いなし |

パーサーは3つの記号と5つのコード、すなわち`$`、`€`、`£`、USD、EUR、GBP、CAD、AUDを読み取ります。それ以外は`USD`にフォールバックし、読めないテキストは空白のままになります。

千の区切りとしてピリオドを使うと失敗する。`45.000 €`は浮動小数点数`45.0`として読まれるため、範囲が収束し、Sweepyは空白を格納する。ドイツ語、オランダ語、イタリア語、ポルトガル語の求人掲載ではそのように給与が記載されている。これら4市場では空白の列が最も頻繁に表示される。カンマを用いたユーロ金額は問題なく機能する。

パーサーが拡張されるまでに行うべきこと：

- 下限を信頼する前に`currency`列を読むこと。ドバイやラゴスのカードでは、ボードにディルハムやナイラが印刷されている場合でも`USD`と表示されることがある。
- ナショナルボード上の空欄`min_amount`を、欠落した給与としてではなく、パース失敗として扱う。
- ドル、ユーロ、ポンド市場の外で`min_salary`を除外し、代わりにスコアで順位付けする。

## 言語

各国の職務名はその国固有の言葉で届く。Sweepyは42か国を9つのロケールにマッピングする：

| ロケール | 国 | 例示職務名 |
|---|---|---|
| `en-GB` | 4 | `staff nurse`, `warehouse operative` |
| `en-CA` | 1 | `registered practical nurse` |
| `es` | 19 | `ejecutivo de ventas`, `enfermero` |
| `fr` | 6 | `chargé de clientèle` |
| `pt` | 5 | `assistente administrativo` |
| `de` | 3 | `Sachbearbeiter` |
| `it` | 2 | まだローカルブロックなし |
| `sv` | 1 | `lagermedarbetare` |
| `nl` | 1 | `magazijnmedewerker` |

ローカルブロックは`en-GB`で17セクター、`en-CA`で3セクターをカバーし、位置は25、31、53です。スペイン語は5つをカバーし、位置は15、29、41、43、53です。フランス語、ドイツ語、ポルトガル語、スウェーデン語、オランダ語はそれぞれ4つをカバーし、位置は15、41、43、53です。イタリア語はカバーしません。

- **ローカルタイトルは1つのリクエストを消費する。** 各ブロックは`search`タイトルをリクエストに分離し、`match`タイトルはリクエストを消費せずに認識範囲を広げる。`search.max_locale_queries`はデフォルトでリクエスト数を4件に制限し、`0`はすべてのローカルタイトルを送信する。その後、マドリードのセールスプロファイルは4件のスペイン語タイトルを要求し、残りを認識する。
- **`search.locale`が国を上書きする。** `en-GB`を設定したマドリードプロファイルは英語の標準値を保持する。
- **イタリア語はマッピングされるがブロックがない。** セクターファイルがイタリア語のタイトルを列挙したら`locale: "it"`を設定する。それまでは英語のリストが実行される。

フィルターは英語のままです。`shifts`、`schedules`、`credentials_required`、`credentials_excluded`は英語の単語と一致するため、`jornada completa`は`full-time`と決して一致せず、`turno de noche`は`night`と決して一致しません。英語圏以外の市場では4つすべてを空欄のままにするか、ローカル投稿で実際に使用されている用語を記入してください。

英語で書かれた履歴書はローカル言語の投稿では低いスコアとなる。キーワードの重複は単語を比較するものであり、スペイン語の投稿は英語の履歴書とほとんど共通語句を持たない。その場合、スコアをランキングシグナルとして読み取ること。

## 距離および地名

- **`radius_km`は地名辞書を通じて展開されます。** `data/geo/cities.csv`は244カ国にまたがる人口15,000人以上の34,255都市を一覧表示し、チェックアウトにこれが含まれます。
- **小さな町では解決できない場合があります。** GeoNamesは人口15,000人で停止するため、最寄りの都市名を指定して半径を広げてください。
- **単位は国に従います。** 米国プロファイルはデフォルトでマイル、その他すべての国はデフォルトでキロメートルです。`search.radius_unit`はいずれかのデフォルトを上書きします。
- **郵便番号には一度構築した国別テーブルが必要です。** チェックアウトには米国テーブルが含まれています。英国には`python tools/fetch_geo_data.py --postal GB`、ドイツには`--postal DE`を実行してください。その後スイープはプロファイル変更なしで`data/geo/postal/GB.csv`を読み込みます。テーブルに含まれない郵便番号、またはテーブルが存在しない国では、エリアを除外する代わりに都市周辺の半径にフォールバックします。
- **名称付き都市は国を制限します。** `locations: ["Hong Kong"]`は香港と九龍を保持し、ロンドンとニューヨークを除外します。
- **アクセントは折りたたまれます。** `São Paulo`は`Sao Paulo`と一致し、`Köln`は`Koln`と一致します。翻訳済み名は地名辞書ファイルの形式である必要があります：`Munich`は解決し、`München`は解決しません。

## 時間

`export.timezone`はレポートファイル名のタイムゾーンを設定します。デフォルトでは`local`、`UTC`、`Europe/Berlin`のようなIANAタイムゾーン、または`+01:00`のようなオフセットを受け付けます。不正な値はスクレイプ開始前に失敗します。

Sweepyは祝日、地域の週末、営業時間をモデル化しません。現地時間03:00のスイープは同じ掲示板を照会します。

## 国別掲示板の特殊事情

| 掲示板 | 市場 | 特殊事情 |
|---|---|---|
| `reed` | 英国 | 支払い範囲と町を含む1ページ27枚 |
| `ba` | ドイツ | 雇用主がエージェンシーに報告する求人を一覧表示します。本文は2番目のリクエストから取得されます |
| `jobtech` | スウェーデン | 給与タイプと町を構造化フィールドとするパブリック検索API |
| `mcf` | シンガポール | シンガポール法では構造化給与が義務付けられています。各応答は253 KBで、最大13秒かかる場合があります |
| `bayt` | アラブ首長国連邦 | 1ページあたり30枚、応答に22秒かかります。ボードは45秒のタイムアウトを設定しています |
| `jobbank`, `talentca` | カナダ | 連邦および商業ボードで、1ページあたり25枚と20枚です |
| `elempleo`, `empregos` | コロンビア、ブラジル | 1ページあたり20枚で、それぞれ雇用主名が記載されています |
| `mjm:ng`, `mjm:ke`, `mjm:za` | ナイジェリア、ケニア、南アフリカ | 3つのホスト上の1つのリーダーで、価格はナイラ、シリング、ランドで表示されます |
| `cj`, `tnj` | 南アフリカ、チュニジア | ランドの範囲とフランス語のカード |
| `jbm:gh`, `jbm:ng`, `jwk` | ガーナ、ナイジェリア、ケニア | バッジ行には町、雇用形態、給与が一覧表示されます |
| `jobswa`, `qldjob` | 西オーストラリア、クイーンズランド | 州ボードです。その州の外での検索ではスキップされます |
| `ethical`, `nzgovt` | オーストラリア、ニュージーランド | 非営利部門および公共部門向けの全国ボード |

`jobswa`と`ethical`は1単語ずつ一致します。両方とも`head_word: true`を宣言するため、`Shop Assistant`検索は`shop`を要求し、結果を保持します。`sources.locale_boards.queries`を設定したプロファイルはそれを上書きし、自分が書いた内容そのものを送信します

`jobswa`、`mcf`、および`bayt`はプレーンなリクエストを拒否します。`jobswa`は5つの隠しフィールドを送信し、Turbo Streamを返します。`mcf`には長いタイムアウトが必要で、`bayt`には45秒かかります。各リーダーは自身のケースを処理し、ボットチェックを返すボードは空のマーケットを報告する代わりに名前付きエラーを発生させます。

## Sweepyが海外でできないこと

- **ビザまたは就労許可フィルターなし。** Sweepyは投稿内容を読み取るだけで、あなたの就労権を把握していない。
- **通貨換算なし。** ある通貨には下限が適用され、別の通貨の範囲は比較から除外される。
- **現地言語スコアリングなし。** 英語の履歴書は別の言語の投稿では低いスコアとなる。
- **資格相当性なし。** `credentials_required`は単語を照合し、ライセンスを照合しない。`C+E`は`CDL-A`と一致しない。
- **ボット壁の背後にあるボードなし。** SEEK、CareerOne、I Work for New South Wales、NEOGOV、hh.ru、Wuzzuf、およびその他は設計上除外されている。

## 初回実行後にログを読む

ルーティングが変更されると、ログにはこれらの行のいずれかが出力される：

```text title="ロケール決定を示すログ行を記録する"
Locale board MyCareersFuture serves SG; set sources.locale_boards.enabled: true to read it.
Country: undetermined, so Indeed is asked for the United States.
Locale board Jobs WA covers Western Australia only; this search is in Sydney, Australia, so the board is skipped.
Titles go to the boards in English: no local titles for Japan (JP) yet. Write the words you want with search.title_aliases.
```

- 最初の行は、ブロックがオフの間にあなたのマーケットが対象とするボードを報告する。
- 2番目は、ログが国を一切見つけられなかったことを意味する。場所とともに国を記述せよ。
- 3番目は、州のボードが別の州を対象としていることを意味する。Sweepyはそのボードをスキップする。
- 4番目は、タイトル言語にまだ単語がないことを意味します。スウィープは英語のタイトルを送信します。

次に、完全なボード一覧については[Sweepyのソースとプラットフォーム](https://pvega62.github.io/software/ja/docs/sweepy/reference/sources-and-platforms.md)を、パーセンテージが何を測定するかについては[スコアリングと制限](https://pvega62.github.io/software/ja/docs/sweepy/guides/scoring-and-limits.md)を参照してください。
