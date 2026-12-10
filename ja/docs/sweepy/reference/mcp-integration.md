# MCPを使用したAIアシスタントからSweepyを実行する

> Sweepyの内蔵MCPサーバーをAntigravity、Claude Desktop、またはVS Codeに接続し、会話からスウィープ処理を実行できます。

AIアシスタントを使えば、Sweepyを自動的に実行することができます。必要な役割を説明するだけで、アシスタントが代わりにSweepyを起動してくれます。端末コマンドの入力を求められることはありません。

その接続は**Model Context Protocol (MCP)**を使用しています。MCPとは、AIアシスタントとコンピューターにインストールされているツールをつなぐための共通言語です。Sweepyには`server.py`内に組み込まれたMCPサーバーがあり、`stdio`経由で動作するため、ローカルでクライアントと通信し、ネットワークポートを開く必要はありません。

:::note
MCPはオプションです。SweepyはAIアシスタントなしでも端末コマンドのみで完全に動作します。サーバーは同じエンジンの上に会話機能を追加しており、候補者がなぜ適任かを判断し、その理由を記録することも可能です。
:::

## 接続する前に

- [インストール](https://pvega62.github.io/software/ja/docs/sweepy/installation.md)を完了させてください。そうするとPythonおよびSweepyの依存関係が確立されます。`mcp`および`anyio`パッケージは`requirements.txt`と共に到着します。
- `server.py`への絶対パスに注意してください。そのパスをクライアントの設定に貼り付けてください。
- MCP設定を変更した後は、AIクライアントを再起動してください。

## 利用可能なツール

Sweepyはアシスタントに18個のツールを提供します。各ツールはJSONというペイロードを返します。また、それぞれが「読み取り専用（read-only）」、「破壊的（destructive）」、「単純再実行可能（idempotent）」、「オープンワールド（open-world）」の4つの属性を持っています。

| ツール | 機能 |
| :--- | :--- |
| `engine_catalog` | 各地域のエンジン数、ボード数、シード数を報告し、それを提供している国内のボードも示す。 |
| `configure_engines` | 保存されたプロフィールにエンジンおよびボードの選択肢を適用する。 |
| `create_profile` | PDFやDOCXの履歴書からYAMLのプロフィールを作成し、検証した後に保存する。 |
| `profile_interview_questions` | アシスタントが同じインタビューを実施できるように、ウィザードの質問内容を返します。 |
| `create_profile_from_interview` | 質問IDに基づいてインタビューの回答からプロフィールを作成する。 |
| `set_portfolio` | 保存されたプロフィールにポートフォリオのURL、ファイル、またはアイテムリストを添付する。 |
| `run_sweep` | バックグラウンドで5段階のパイプラインを実行し、確定的な結果を出力する。 |
| `get_sweep_status` | 実行中の処理を待機し、その進捗状況を報告する。|
| `get_jobs` | 現在のセッションで保持されているカードをスコア順に表示します。 |
| `submit_judgments` | カード内の決定的な情報を、あなたのアシスタントの判断に置き換えます。 |
| `import_jobs` | アシスタントが他の場所で確認した求人情報を追加する。 |
| `site_search` | ATS のホストを対象に `site:` 検索を実行し、見つかった求人を返します。 |
| `render_report` | 現在のセッションからカードのPDFをレンダリングします。|
| `get_results` | ディスクから最新のスウェープ結果を読み取る。|
| `export_report` | 既存のスウェープデータからPDF、PNG、CSV、またはJSON形式のファイルを再生成する。|
| `clear_history` | 特定のプロフィールに関する報告内容を削除する。|
| `convert_document` | サポートされているドキュメントをPDF形式に変換する。|
| `convert_docx` | DOCX形式の履歴書をPDF形式に変換する。|

[MCPツールの参考情報](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-tool-reference.md)を参照してください。そこにはすべてのパラメータ、デフォルト値、ペイロード、ヒントが記載されています。

## 求人検索エンジンの選択方法

アシスタントは`engine_catalog`から処理を開始します。このツールはインストール状況、認証情報の準備状態、国別カバレッジ範囲、プロフィールの所属国に対応する求人サイトの一覧を提供しますが、具体的な検索エンジンの選択は行いません。アシスタントはこれらの情報をもとに判断を下します。

`configure_engines`は選択結果を保存されたプロフィールに書き込みます。`engines`、`boards`、`locale_sites`の情報が使用され、各エンジンは変更前に事前チェックを受けます。`dry_run`は計画内容を報告しますが、実際の処理は行いません。

`sources_config`を省略すると、`create_profile`によりJobSpyおよびATSエンジンが有効になりますが、雇用主の情報リストは自動的には読み込まれません。Sweepyはプロフィールの所属国に対応する求人サイトを追加し、インストールが完了していて設定が必要ないオプションエンジンも有効にします。`enabled_engines`および`engines_not_enabled`の情報が返されるため、どのエンジンが実行中か、どのエンジンに設定が必要かを確認できます。

OpenRolesでは企業名が必要です。`sources.seed_lists.enabled: true`を選択すると、厳選された雇用主リストに登録されます。それ以外の場合は企業名を直接入力してください。`engine_catalog`を選択するとオプションである`seeded_boards`の情報が表示されますが、Sweepyではオプトインしない限りこれらの情報は読み取られません。また、Sweepyはオプションパッケージを自動的にインストールしません。エンジンの設定や認証情報、検索条件が必要な場合は、それぞれ明示的に選択する必要があります。

エンジンを明示的に選択する場合は`sources_config`を指定してください。Sweepyはその選択内容のみを保持し、他のエンジンは追加しません。このJSONでは2つのエンジンが選択されます。

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

## 米国以外での検索

アシスタントに検索対象の場所を指定すると、Sweepyがその場所の国情報を自動的に判別します。

```json
{
  "name": "Alice Chen",
  "titles": ["Account Executive"],
  "location": "London, United Kingdom",
  "resume_path": "C:/cv/alice.pdf",
  "engines": ["jobspy", "ats", "keyed_api"],
  "locale_sites": ["reed"]
}
```

検索対象の場所には3つのルールが適用されます：

- **その場所には国別の求人サイトが存在しなければならない。**`locale_sites`はイギリスの検索では`reed`を受け付けますが、ロンドンの検索では`mcf`は拒否されます（そのサイトはシンガポールを対象としているため）。
- `search.country`が場所情報を上書きする。プロフィールで`GB`が指定されている場合、場所情報が不明確でもそのルートが維持される。
- **タイトルの言語は国に応じて決定される。**スペイン語圏の検索では、`max_locale_queries`で指定された言語のタイトルが使用される。

給与情報の解析機能や英語専用のフィルターにより、他の市場での検索が制限される。[ロケールに関する注意事項](https://pvega62.github.io/software/ja/docs/sweepy/locale-caveats.md)に詳細が記載されている。

## 一度限りの検索やハイブリッド型の検索フロー

Sweepyには2つの検索モードがある。アシスタントにどれだけの判断を任せたいかに応じてモードを選択してください。

**一度限りの検索モード。**アシスタントがすべての設定を行い、各求人のキーワードと履歴書の一致度に基づいて評価を行う。

```text
create_profile -> run_sweep -> get_results -> export_report (optional)
```

**ハイブリッド型の検索モード。**アシスタントが各求人情報を確認し、レポート作成前に独自の判断を加える。

```text
run_sweep -> get_jobs -> submit_judgments -> render_report
```

クライアントのタイムアウト後も検索を継続できる。`run_sweep`が`sweep_status: "running"`を返したら、`get_sweep_status`を呼び出して`job_id`の情報を使用し、`completed`の結果が得られるまで処理を続ける。その後`get_jobs`に進む。

:::tip
正常に機能するレポートを作成するために大規模な言語モデル（LLM）は不要です。`run_sweep`ツールだけで、テキストデータから完全な求人情報のPDFを生成できる。
:::

各カードには、2つのスコアラベルのうちの1つが表示されています：

- `NN% KEYWORD OVERLAP` は決定論的エンジンから生成されるものです。このエンジンは、あなたの履歴書の内容を各求人情報と照合します。
- `NN% MATCH` はあなたのアシスタントから送られてきたものです。これは、`match_pct` の値を使用して `submit_judgments` を呼び出したときに表示されます。

`get_jobs`は、各履歴書データの解析結果（つまり各項目のテキスト）を`resume_documents`として返します。このテキストはカードの横に表示されます。あなたのアシスタントは、求人広告で使用されているATS（Application Tracking System）がそのテキストをどのように解析するかに従って評価を行い、その後`concerns`にその解析処理で失われる情報を記録します。

## スウィープ処理の結果を確認し、補完する

すべてのスウィープ結果を初期データとして扱い、その後各マッチング結果を求人内容と照合する。`run_sweep`の後に`skipped_sources`を確認し、ソースの不具合を報告する。`get_jobs`を使用して求人内容をレビューした後、アシスタントがLLMの判断を下す前に、自分の履歴書や希望条件と各求人内容を比較する。

アシスタントにウェブや検索ツールを使わせて、雇用主のキャリアページやATS（応募管理システム）に掲載されている魅力的な求人を確認させてください。また、Sweepyが見落とした関連する求人も検索できます。確認済みで重複しない求人情報は`import_jobs`を使って追加し、`render_report`でレポートに含めてください。アシスタントは求人情報を自作したり、欠けている情報を推測で埋めたりしてはいけません。

SweepyのURLチェッカーでは、ホストがアクセスをブロックしたり、リクエストにレート制限をかけたり、タイムアウトしたりした場合、一部のURLが未検証のままとなります。403や429のエラーコードが投稿の有効期限切れを意味するわけではありません。可能であれば、アクセス可能な雇用主の情報源でその掲載内容を確認してください。もしアシスタントに検索ツールがなかったり、情報源が利用できない場合は、結果が不完全である可能性があることを明記してください。エラー発生後に設定を変更せずに同じスキャンを繰り返すことは避けてください。

## AntigravityまたはClaude Desktopに接続する

クライアントのMCP設定ファイルに「Sweepy」を追加してください。その設定ファイルの名前は、クライアントに応じて`mcp_config.json`または`claude_desktop_config.json`となります。

```json title="mcp_config.json"
{
  "mcpServers": {
    "sweepy": {
      "command": "python",
      "args": [
        "/path/to/sweepy/server.py"
      ]
    }
  }
}
```

`/path/to/sweepy`を自分のSweepyフォルダーの絶対パスに置き換えてから、クライアントを再起動してください。登録が完了すると、次のように仕事を依頼できます：

- アレックスのためにSweepyプロフィールを作成し、ニューヨークでパラリーガルや法律アシスタントの職を探します。履歴書は`path/to/resume.pdf`にあります。
- 「パラリーガルのプロフィールを使ってスキャンを実行し、上位5件のマッチング結果を表示してください。」
- 「最後の`alex_rivera_paralegal`スキャンデータからPDFを再生成し、そのコピーを`results/`フォルダに保存してください。」
- 「`path/to/notes.md`を元のファイルの隣にPDF形式で変換する。」

:::caution[Sweepyフォルダ外への書き込み]
すべての書き込みツールはデフォルトで「Sweepy」フォルダ内に格納されます。デスクトップに保存するようなリクエストは、`SWEEPY_ALLOW_EXTERNAL_WRITES`環境変数を`1`に設定するまで失敗します。
:::

## VS Codeに接続する

VS Codeは追加の拡張機能なしでMCPサーバーに接続できます：

1. コマンドパレットを開き、`MCP: Add Server`を実行してください。
2. 「Command (stdio)」を選択し、コマンドとして`python`を入力します。その引数として`server.py`の絶対パスを追加してください。
3. サーバーの名前を`sweepy`と指定し、次に設定の保存先を選択してください。
4. Sweepyのツールがチャットパネルに表示されていることを確認し、そこからそれらを呼び出してください。

ワークスペース全体で使用するファイルについては、プロジェクトに`.vscode/mcp.json`を追加してください。VS Codeの形式では、トップレベルの`servers`オブジェクトが使用されます。

```json title=".vscode/mcp.json"
{
  "servers": {
    "sweepy": {
      "type": "stdio",
      "command": "python",
      "args": [
        "/path/to/sweepy/server.py"
      ]
    }
  }
}
```

## /sweepyスキルをインストールしてください

Sweepyは、Copilot CLI、Claude Code、Antigravity、およびその他のスキル情報を読み取るコマンドラインツール向けに`/sweepy`というスキルを提供しています。このバンドルされたフォルダを、ご使用のツールのスキルディレクトリにコピーしてください。

```bash title="ターミナル"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

前のセクションで登録したMCPサーバーを再起動してください。このスキルでは3つのコアな処理フローが説明されています。

- 新しいスクレイプを開始するには、`create_profile`を呼び出した後に`run_sweep`を呼び出します。
- スクレイプの結果を表示するには、トップマッチやプレイブックを見る場合は`get_results`を、全データを表示する場合は`get_jobs`を呼び出します。
- 結果をCSVファイルにエクスポートするには、`export_report`に`formats=["csv"]`を指定して呼び出します。

このスキルでは、MCPサポートのないコマンドラインツールへの対応方法も説明されています。

```bash title="ターミナル"
sweepy --setup                         # interactive profile wizard
sweepy --profile profiles/your_profile.yaml
sweepy --docx resume.docx              # convert a DOCX resume to PDF
sweepy --convert notes.md              # convert any supported document to PDF
```

## すべてを1つのプロンプトで設定する

このプロンプトをコピーして、AIコマンドラインセッションやIDEのチャットに貼り付けてください。

```text
Set up Sweepy on this machine. Complete these steps in order:

1. Clone or download the Sweepy repository.
2. Run `pip install -r requirements.txt` in the repository root.
3. Register `server.py` in the MCP configuration as a stdio server. Use the command `python` and args pointing at `server.py`.
4. Copy the `skills/sweepy` folder into the CLI's skills directory.
```

## より多くのプロンプトパターンを学ぶ

リポジトリ内の[AGENTS.md](https://github.com/pvega62/sweepy/blob/main/AGENTS.md)には、ツールの処理順序、各ツールに関するガイダンス、およびプロンプトパターンが記載されています。このページのフロー以上の高度な自動化が必要な場合は、ぜひご覧ください。
