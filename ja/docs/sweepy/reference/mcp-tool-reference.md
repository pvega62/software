# Sweepy MCPツールリファレンス

> Sweepy MCPの13個のツールすべてを参照できます。各ツールのパラメータ、デフォルト値、返されるペイロード、およびMCPの動作に関するヒントが記載されています。

`server.py`にあるMCPサーバーは13個のツールを提供しています。[MCP統合](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-integration.md)ページでは登録方法や一般的なワークフローについて説明しています。このページには各ツールの処理内容がリストアップされているため、アシスタントが実行する前にその動作を予測できます。

## レスポンスペイロード

各ツールはテキストコンテンツブロック内でJSON形式の文字列を返します。成功した場合のペイロードは`"status": "ok"`で始まり、失敗した場合のペイロードは`"status": "error"`で始まり、失敗原因を説明する`message`が含まれます。また、失敗した処理には`job_id`および`sweep_status: "failed"`も報告されます。

アシスタントは`tools/call`のリクエストでツールを呼び出します。この処理には長時間の待機時間が伴います。

```json title="Request"
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "run_sweep",
    "arguments": {
      "profile_path": "profiles/tech_writer.yaml",
      "wait_seconds": 300
    }
  }
}
```

```json title="Response, truncated"
{
  "status": "ok",
  "sweep_status": "completed",
  "job_id": "b41e9c0d7a12",
  "discovered_count": 137,
  "new_count": 41,
  "previously_seen_count": 96,
  "active_count": 137,
  "top_match": {
    "title": "Senior Technical Writer",
    "company": "Acme",
    "match_score": 92,
    "url": "https://example.com/jobs/4412"
  },
  "reports": {
    "pdf": "C:\\Users\\Alex\\sweepy\\results\\tech_writer_mcp_2026-10-27-223115.pdf",
    "csv": "C:\\Users\\Alex\\sweepy\\results\\tech_writer_mcp_2026-10-27-223115.csv"
  },
  "card_count": 24,
  "assessment_mode": "agent",
  "assessment_required": true,
  "elapsed_seconds": 214.6,
  "message": null
}
```

完全なペイロードには`top_roles`、`job_ids`、`skipped_sources`、`debug_log`が含まれます。

## 動作に関するヒント

Sweepyは各ツールに対して4つのMCPアノテーションを定義しています。互換性のあるホストはこれらのヒントを読んだ上でツールを呼び出します。

| ヒント | 意味 |
|:-----|:--------|
| `readOnlyHint` | この呼び出しでは変更内容は永続化されません。 |
| `destructiveHint` | この呼び出しではファイル、プロファイル、履歴が上書きまたは削除される可能性があります。 |
| `idempotentHint` | 同じ呼び出しを繰り返しても同じ結果になります。 |
| `openWorldHint` | この呼び出しはローカルマシンを超えて実行されます。 |

| ツール | 読み取り専用 | 破壊的 | 非再帰的 | オープンワールド（外部システムとの連携可能） |
|:-----|:----------|:------------|:-----------|:-----------|
| `create_profile` | いいえ | はい | はい | いいえ |
| `set_portfolio` | いいえ | はい | はい | いいえ |
| `run_sweep` | いいえ | はい | いいえ | はい |
| `get_sweep_status` | いいえ | いいえ | はい | いいえ |
| `get_jobs` | いいえ | いいえ | はい | いいえ |
| `submit_judgments` | いいえ | はい | はい | いいえ |
| `import_jobs` | いいえ | はい | はい | はい |
| `render_report` | いいえ | はい | はい | いいえ |
| `get_results` | はい | いいえ | はい | いいえ |
| `export_report` | いいえ | はい | はい | いいえ |
| `clear_history` | いいえ | はい | はい | いいえ |
| `convert_document` | いいえ | はい | はい | いいえ |
| `convert_docx` | いいえ | はい | はい | いいえ |

## プロファイルおよびスイープツール

### `create_profile`

有効な各エンジンを検証した後、プロフィールファイルを作成する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `name` | 文字列 | 必須 | プロフィールに記載されるフルネーム。 |
| `titles` | 文字列配列 | 必須 | 対象となる職務タイトル（例：`["Technical Writer", "UX Writer"]`）。 |
| `location` | 文字列 | 必須 | 対象となる所在地（例：`"New York, NY"`）。 |
| `resume_path` | 文字列 | 必須 | PDFまたはDOCX形式の履歴書のパス。 |
| `resume_tracks` | オブジェクト配列 | `null` | 履歴書ごとに1つのエントリー。各エントリーには`name`およびオプションの`path`が含まれる。Sweepyは各投稿を対応するトラックに基づいて評価する。 |
| `portfolios` | オブジェクト配列 | `null` | ポートフォリオのエントリー。各エントリーには`track`、`url`、`path`、`pieces`がオプションで含まれる。 |
| `pieces_per_card` | 整数 | `3` | 各ポートフォリオエントリーの件数（1～10）。 |
| `remote_only` | ブール値 | `false` | 結果を100％リモートワークの職務に限定する。 |
| `include_hybrid` | ブール値 | `true` | ハイブリッドワークの職務も結果に含める。 |
| `min_salary` | 整数 | `0` | 年間最低基本給。0の場合、最低基本給は設定されていません。 |
| `must_have_skills` | 文字列配列 | `null` | マッチングを促進するスキル用語。 |
| `synonyms` | 配列の配列 | `null` | 代替可能な用語グループ（例：`[["docs-as-code", "documentation as code"]]`）。 |
| `platforms` | オブジェクト | `null` | プロフィールの`platforms`ブロックに統合されるプラットフォーム情報。 |
| `sources_config` | オブジェクト | `null` | エンジンの選択内容が`sources`ブロックに統合されました。すべてのエンジンは書き込み前に検証されます。 |
| `cache_config` | オブジェクト | `null` | キャッシュ設定（`enabled`および`ttl_seconds`）。 |
| `orchestrator_config` | オブジェクト | `null` | タイムアウトおよびサーキットブレーカー設定。 |
| `history_config` | オブジェクト | `null` | スウィーピング処理で除外される投稿を制御する設定。 |
| `job_tracking` | ブール値 | `true` | CSVにジョブ追跡用の列を追加し、以前の値も引き継ぐ。|
| `assessment` | 文字列 | `"agent"` | レポート制御機能。「`agent`」は、いずれかのカードにキーワードの重複がある場合にレポートの生成をブロックする。「`keyword`」はキーワードのみを含むレポートの生成を許可する。|
| `output_filename` | 文字列 | `null` | カスタムパス。「`profiles/{name}_{title}.yaml`」をデフォルト値とする。「Sweepy」は両方の部分を小文字に変換し、非英数字の文字をすべて「`_`」で置き換える。|

`orchestrator_config`は、`timeout_per_source_seconds`および`circuit_breaker`オブジェクトを受け取り、その中の`failure_threshold`と`cooldown_seconds`を処理します。

`history_config` は `enabled`、`retention_days`、`match`、`path` を受け取ります。`retention_days` はデフォルトで `4` となります。`match` は `url` または `url+role` を受け付け、`path` はデフォルトで `~/.sweepy/history.db` となります。

`portfolios` オンラインURL、ローカルPDF、Markdown、テキストファイル、またはファイルリストを受け取る。エントリに`track`を指定して各トラックごとに別のポートフォリオを保持し、選択したファイルを`submit_judgments`に`portfolio_highlight`として渡す。[`set_portfolio`](#set_portfolio)を使用して既存のプロフィールのポートフォリオを変更する。

`profile_path`、`enabled_engines`、`engines_not_enabled`、および新しいプロフィールの`resume_documents`を返す。各履歴書エントリは`path`とそれを使用するトラックを表示するが、解析されたテキストは含まない。

### `set_portfolio`

保存されたプロフィールが指定したポートフォリオを追加または置き換える。ユーザーがポートフォリオの名前を指定した後にこの処理を実行する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | 必須 | 既存のプロフィールファイル（YAML）へのパス。 |
| `portfolios` | オブジェクトの配列 | `null` | 追加するエントリー。`track`がないエントリーはすべてのトラックに適用されます。`replace`を空のリストとして渡すと、すべてのポートフォリオが削除されます。 |
| `replace` | ブール値 | `false` | 新しいポートフォリオを追加する前に、保存されているポートフォリオを削除します。`false` 新しいエントリーの名前が既存のエントリーと同じ場合は、その保存データを保持します。 |
| `pieces_per_card` | 整数 | `3` | カードごとにリストアップされるポートフォリオ作品の数（1～10）。未設定の場合は保存された値のまま保持。 |

`portfolios`、`pieces_per_card`、あるいはその両方を渡します。各エントリには、オプションの `track`、オプションの `url` または `path`、およびオプションの `{title, url, tags}` からなる `pieces` リストを指定します。

`profile_path`、`resume_tracks`、`portfolio_configured`、`portfolio_sources`、`portfolio_pieces_per_card`、`portfolio_guidance`を返します。プロフィールにポートフォリオがない場合は、`portfolio_guidance`でユーザーに何を尋ねるべきかが示されます。

### `run_sweep`

5段階のパイプラインを開始し、確定的なキーワードの重複スコアを返します。LLM（大規模言語モデル）の判断は行いません。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | `null` | プロファイルのパス YAML。省略された場合、Sweepyは最後に保存されたプロファイルを使用し、次に`profiles/`にある最新のプロファイルを使用し、その後ディスク上の最初の従来のプロファイル（`profiles/custom_profile.yaml`、`profiles/paralegal_nyc.yaml`、または`config.sample.yaml`）を使用する。 |
| `deduplicate` | ブール値 | `true` | この実行では、異なるボードから重複するURLやマッチする投稿を統合します。 |
| `include_seen` | ブール値 | `false` | 以前のスキャンで取得した投稿内容を表示し、その履歴を更新する。 |
| `wait_seconds` | 整数 | `45` | コールが処理結果を返すまでの最長待機時間。値の範囲は0から600です。 |
| `timestamp` | string | `null` | レポートファイル名に使用されるユーザーのローカル時間。形式は`YYYY-MM-DD-HHMMSS`またはISO 8601です。アシスタントが会話から既に把握している時間を渡し、各レポートにはサーバーの時間ではなくユーザーの時間が表示されます。 |

ライブスキャンの実行時間はクライアントのタイムアウトよりも長くなることが多いため、パイプラインはバックグラウンドスレッドで処理を行います。`sweep_status: "running"`を返す呼び出しには`job_id`が含まれており、そのIDを`get_sweep_status`に渡します。状態が`completed`になるまでそのIDを使用します。

同じプロファイルとフラグを使用した2回目の呼び出しは、新たなジョブを開始するのではなく、実行中のジョブに追加されます。サーバープロセスは継続して実行されなければなりません。スウィーピー（Sweepy）のジョブIDはメモリ内に常に保持されており、再起動するとこれらのIDはクリアされます。

以下のいずれかのペイロードが返されます：

- 実行中：`sweep_status`、`job_id`、`progress`。`step`、`total`、`label`、`elapsed_seconds`、`debug_log`、`message`も含まれています。
- 完了済み：`sweep_status`、`job_id`、`discovered_count`、`new_count`、`previously_seen_count`、`active_count`、`top_match`、`top_roles`、`reports`、`job_ids`、`card_count`、`assessed_count`、`assessment_mode`、`assessment_required`、`skipped_sources`、`elapsed_seconds`、`debug_log`、および`message`。`top_roles`には最初の5つの役割が含まれています。
- 失敗: `status: "error"`, `message`, `job_id`, および `sweep_status: "failed"`。

`job_id` が開始したスウィープの進捗状況を待機します。

発見された投稿がすべて重複している場合、`previously_seen_count`は合計数を報告し、`active_count`は0を報告します。`include_seen`を`true`に設定した上で`run_sweep`を呼び出してこれらの投稿を確認してください。

MCPスウィープ処理では、コマンドラインで指定されたアーティファクト名そのままが書き出され、`mcp`というマーカーが付加されます（例：`results/tech_writer_mcp_2026-10-27-223115.pdf`およびそれに対応する`.csv`、`.json`ファイル）。一方、CLIやウィザードを使用した場合はマーカーなしでファイル名が書き出されるため、フォルダ内でどのパスから各レポートが生成されたかがわかります。`timestamp`を指定することで、ファイルにユーザー自身の日時がスタンプされます。これを指定しない場合、Sweepyはプロフィール内の`export.timezone`から現在時刻を読み取ります。

### `get_sweep_status`

`run_sweep`によって開始された処理が完了するのを待ち、その進捗状況を報告する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `job_id` | 文字列 | `null` | `run_sweep` からスウィープ処理のIDを取得する。デフォルトでは最新のジョブが使用される。 |
| `wait_seconds` | 整数 | `45` | コールが処理結果を返すまでの最長待機時間。値の範囲は0から600です。 |

各レスポンスは、対応する`run_sweep`の結果と同じフィールドを返します。`job_id`が欠落している場合や未知の場合は、`run_sweep`を参照するエラーが返されます。

完了したスウィープ処理では、そのカードもライブセッションに読み込まれるため、`get_jobs`、`submit_judgments`、`render_report`は「`completed`」という状態になった時点で動作します。

### `get_jobs`

現在のセッションに保存されているカード記録を、キーワードの重複度または提出されたマッチスコアに基づいてランク付けして返します。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 文字列 | `null` | 保存されたセッションを読み込むために使用されるプロファイル識別子。例：`pedro_writer`。 |
| `results_dir` | 文字列 | `"results"` | `report_session.json` を含むフォルダー。 |
| `limit` | 整数 | `null` | 返却するカードの数。0を指定するとすべてのカードが返される。Sweepyでは最低1枚の返却が必須となっている。 |
| `needs_description` | ブール値 | `null` | `true`は投稿内容のないカードのみを返します。`false`は投稿内容のあるカードのみを返します。 |

アクティブなプロフィールの`count`、`session_count`、`needs_description_count`、`jobs`、および履歴書（resume）データを返します。スキャン処理が実行中には、ペイロード（payload）に`sweep_status`、`running_job_id`、`progress`、そしてそのスキャン処理以前のカード情報を警告する`message`が追加されます。

#### レジュームドキュメント

`resume_documents` には、履歴ファイルごとに 1 つのエントリがリストされます。各エントリには、`path`、そのファイルを使用する `tracks`、および解析済みのドキュメントである `text` が記載されています。同じファイルを共有するトラックは 1 つのエントリを共有するため、Sweepy ではテキストが重複することはありません。 また、ペイロードには `resume_default_path`、`resume_configured`、および `resume_guidance` も含まれます。

アシスタントがそのテキストを評価します。プロフィールの`must_have_skills`および`synonyms`に基づいてキーワードの一致を判断します。評価対象は候補者ではなくYAMLです。

アシスタントは、採用担当者がファイルを読む方法そのままでファイルを解析します。転職可能なスキル、経験年数、専門分野、使用するツール、および各項目の内容を考慮してスコアを算出します。その後、求人広告に使用されている応募者管理システム（ATS: Applicant Tracking System）の解析方法に従ってファイルにスコアを付けます。

- 標準的な`Experience`または`Skills`セクションに記載されている用語は、証拠として扱われます。
- 表、ヘッダー、フッター、画像、または2列のサイドバー内にある同じ用語は評価対象外となります。
- 応募リンクからATSの名称（Workday、Greenhouse、Lever、Ashby、iCIMS、Taleo、Workable、SmartRecruitersなど）が判明した場合、それをアシスタントが明記します。
- パーサーが認識できない情報は`concerns`に記載されます。

ファイルが欠落している場合や読み取れない場合、`text`の値は空のままとなりますが、エラーは表示されません。ファイルのパス自体は表示されるため、アシスタントは問題を報告できます。

### `submit_judgments`

アシスタントの評価結果は1つのカードにまとめられるか、一括で処理されます。nullでないフィールドのみが変更されます。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `job_id` | 文字列 | `null` | `run_sweep`または`get_jobs`から取得した安定したカードID。`judgments`を指定しない限り必須です。 |
| `match_pct` | 整数 | `null` | 0から100までのマッチ率。まず`resume_documents`を参照し、その後求人広告のATSの解析方法に従ってファイルにスコアを付けます。この値を指定するとカードのラベルが`MATCH`に変更されます。 |
| `resume_track` | 文字列 | `null` | カードに表示される履歴書のトラック（追跡情報）。 |
| `resume_color` | 文字列 | `null` | そのトラックに関連するバッジの色。 |
| `domain` | 文字列 | `null` | カードに表示される役割の専門分野。 |
| `summary` | 文字列 | `null` | カードの要約テキスト。 |
| `requirements` | 文字列 | `null` | 経歴書の内容と役割の関連性を示す説明文。 |
| `alignment` | 文字列 | `null` | 履歴書の証拠資料をその役職に関連付けることに注意してください。 |
| `concerns` | 文字列 | `null` | 候補者に不利な点：満たされていない要件、経験年数のギャップ、専門分野の不一致、現場での期待との差異、基本給以下の給与、またはパーサーが処理できないデータなど。 |
| `has_extended_response` | 文字列 | `null` | 応募フォーマット（ポータルやメールなど）。 |
| `app_format` | 文字列 | `null` | 給与に関する情報。 |
| `comp` | 文字列 | `null` | 福利に関する情報。 |
| `benefits` | 文字列 | `null` | カードのテーマ設定。 |
| `page_theme` | 文字列 | `null` | カードテーマのオーバーライド。 |
| `portfolio_fit` | 整数 | `null` | 0から100のポートフォリオスコア。このカードでは`PORTFOLIO FIT`として表示される。 |
| `portfolio_highlight` | 文字列 | `null` | このアプリケーションで送信する情報の名称です。この項目がないカードは、プロフィールに保存されている情報を表示します。|
| `description` | 文字列 | `null` | スウィーピー（Sweepy）が解析できなかったカードのURLから読み取られた投稿内容です。|
| `judgments` | 配列 | `null` | 判断対象となるオブジェクトの一覧で、各オブジェクトには`job_id`およびそれに続く任意のフィールドが含まれます。これを`job_id`と組み合わせてはいけません。|

プロフィールではなく、ドキュメント自体を評価してスコアを付けます。`get_jobs`は解析された履歴書のテキストを`resume_documents`として返し、`must_have_skills`および`synonyms`は解析処理の結果のみを提供します。サイドバーのグラフィック内に表示されるスキルセットなど、解析エンジンが見落とす可能性のある情報も`concerns`に記録します。

統合されたカードデータを`job`として返します。一括処理の場合は`applied`、`jobs`、`rejected`のすべてが返されます。`rejected`ではセッション内に存在しないエントリーのIDが示されます。

### `import_jobs`

独立した調査で発見・検証された役割情報を追加します。スウィーピーはデフォルトでこれらの情報を確認しません。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `jobs_json` | 文字列 | 必須 | JSON カードデータの配列。|
| `validate` | ブール値 | `false` | インポート前に各URLをリンクチェッカーで確認します。|

`imported`および`skipped`の両方を返します。レート制限やボット防止のための応答は未確認として扱われ、そのため投稿が無効であることを証明しません。

### `render_report`

現在のセッションからカードデータをPDF形式で出力します。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 文字列 | `null` | 保存されたセッションを読み込むために使用されるプロファイル識別子。 |
| `results_dir` | 文字列 | `"results"` | デフォルト出力用および保存されたセッション用のフォルダ名。|
| `output_filename` | 文字列 | `null` | PDFファイルのパス。ワークスペース内に存在する必要があります。空の値の場合、`{profile_stem}_mcp_{YYYY-MM-DD-HHMMSS}.pdf`に「」が書き込まれ、`results_dir`にもその名前が反映されます。この名前はコマンドラインで指定された日付と一致し、`mcp`マーカーも追加されます。|
| `playbook` | 文字列 | `""` | プレインテキスト形式の戦略メモです。スウィーピーは`&`および角括弧をエスケープ処理し、`**bold**`を太字で表示します。改行はそのまま保持されます。スウィーピーはテキストをセッションと共に保存するため、後で同じ処理を再度実行する際には保存されたテキストが再利用されます。保存されたテキストがない場合は空の値が使用されます。|
| `timestamp` | 文字列 | `null` | デフォルトファイル名のためのユーザーのローカル時間（`YYYY-MM-DD-HHMMSS`またはISO 8601形式）。`output_filename`が空の場合のみ適用されます。|

`pdf_report`、`pages`、`card_count`、`playbook_saved`のすべてを返します。

プロフィールのデフォルト設定では`report.assessment: "agent"`が有効であり、キーワードの重複がある場合はレンダリングがブロックされます。エラーリストには`unassessed_job_ids`および`unassessed_titles`が記載されるため、アシスタントはどのように評価すべきかを把握できます。`report.assessment: "keyword"`を設定して混合されたレポートを許可するか、`SWEEPY_REQUIRE_JUDGMENTS=1`を使用してすべてのプロフィールに適用するかを選択できます。または`export_report`を設定して特定の条件を適用することもできます。

## 結果および履歴ツール

### `get_results`

ディスクから最新のスウィーピー処理結果を読み取ります。再処理や再評価は行いません。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_stem` | 文字列 | `null` | 結果ファイルをフィルタリングするプロファイル識別子。これを省略すると、最新の結果ファイルが読み取られる。|
| `results_dir` | 文字列 | `"results"` | 結果ファイルが保存されているフォルダー。|
| `limit` | 整数 | `10` | 返すトップロールの数。範囲は1から100まで。|

`result_file`、`pdf_report`、`csv_report`、`total_roles`、`top_roles`を返す。各ロールには`title`、`company`、`location`、`match_score`、`match_kind`、`resume_track`、`domain`、`url`、`playbook`が含まれる。

「`KEYWORD OVERLAP`」とラベル付けされたスコアは、最初の処理で得られた確定的な値です。マッチとして表示する前に`get_jobs`および`submit_judgments`を使用してください。

### `export_report`

既存のスウィープデータからレポートファイルを再構築する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `json_source` | 文字列 | `null` | スウィープ処理の実行パス（JSON）。これは`profile_stem`よりも優先される。|
| `profile_stem` | 文字列 | `null` | 最新のマッチを見つけるために使用されるプロファイル識別子（JSON）。|
| `results_dir` | 文字列 | `"results"` | 結果ファイルが保存されているフォルダー。|
| `formats` | 文字列配列 | `["pdf"]` | 出力形式：`pdf`、`png`、`csv`、または`json`。|
| `candidate_name` | 文字列 | `"Job Seeker"` | PDFヘッダー内の名前。|
| `output_dir` | 文字列 | `null` | 出力フォルダー。デフォルトではソースファイル（JSON）が保存されているフォルダーが使用される。|
| `job_tracking` | ブール値 | `null` | CSVエクスポートにジョブ追跡用の列を追加するかどうか。設定しない場合は、プロファイルの`export.tracking`設定に従う。|

`source_file`、`roles_exported`、`generated`、`errors`を返す。`generated`オブジェクトには`pdf`、`pdf_pages`、`png`、`csv`、`csv_rows`、`json`が含まれる。PNG形式のリクエストの場合はPDFが優先的に出力される。JSONの出力は`{stem}_export.json`を上書きしない。

### `clear_history`

報告された投稿内容を破棄し、次のスウィープ処理で再度報告できるようにする。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `profile_path` | 文字列 | `null` | プロファイル（YAML）のパス。|
| `profile_stem` | 文字列 | `null` | プロファイル識別子（例：`pedro_writer`）。|

`scope`、`cleared`、`remaining`を返す。履歴データはプロファイルごとに管理される。スウィープ処理後に両方のパラメータを指定しない場合、使用されたプロファイルの情報がクリアされる。この場合は`profile_path`または`profile_stem`を指定する必要がある。

## ドキュメント変換ツール

### `convert_document`

`.docx`、`.doc`、`.txt`、`.md`、`.pdf`をPDF形式に変換します。PDFソースファイルはそのまま変更されずに処理されます。レガシーな`.doc`ファイルにはMicrosoft Wordが必要です。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `document_path` | 文字列 | 必須 | 変換対象のファイルのパス。 |
| `pdf_path` | 文字列 | `null` | 出力先のパス。デフォルトはソースフォルダ。 |

`pdf_path` および `source_path` を返す。

### `convert_docx`

`python-docx` と `reportlab` を使用して DOCX 形式の履歴書を PDF に変換する。Microsoft Word が利用可能な場合は `docx2pdf` を使用する。

| パラメータ | タイプ | デフォルト値 | 説明 |
|:----------|:-----|:--------|:------------|
| `docx_path` | 文字列 | 必須 | `.docx` ファイルのパス。 |
| `pdf_path` | 文字列 | `null` | 出力先のパス。デフォルトは DOCX フォルダ。 |

`pdf_path` を返す。

## 書き込みパス

出力結果は必ず Sweepy フォルダ内に保存される。Sweepy フォルダ外に出力するには `SWEEPY_ALLOW_EXTERNAL_WRITES` を `1` に設定する必要がある。処理で開くことができる任意のパスを指定できる。
