# AIアシスタントとMCPを使ってSweepyを実行する

> Sweepyの内蔵MCPサーバーをAntigravity、Claude Desktop、またはVS Codeに接続し、会話の中からSweepyを実行できる。

AIアシスタントが代わりにSweepyを実行してくれる。必要な役割を説明すると、アシスタントが端末コマンドの入力を求める代わりにSweepyを呼び出す。

この接続には**モデルコンテキストプロトコル（MCP）**が使用されます。MCPは、AIアシスタントとコンピューターにインストールされたツールをつなぐための共通言語です。Sweepyには`server.py`に内蔵されたMCPサーバーがあり、`stdio`を介して動作するため、ネットワークポートを開くことなくローカルで通信が可能です。

:::note
MCPはオプションです。SweepyはAIアシスタントなしで、ターミナルコマンドから完全に動作します。サーバーは同じエンジンの上に会話層を追加します。また、アシスタントが各マッチを判断し、候補者が適合する理由を記録できるようにします。
:::

## 接続する前に

- [インストール](https://pvega62.github.io/software/ja/docs/sweepy/installation.md)を完了し、PythonおよびSweepyの依存関係が確立される。`mcp`および`anyio`パッケージは`requirements.txt`と共に到着する。
- `server.py`の絶対パスに注意してください。そのパスをクライアントの設定に貼り付けてください。
- MCP設定を変更した後は、AIクライアントを再起動してください。

## 利用可能なツール

Sweepyはアシスタントに対して17個のツールを公開します。各ツールはJSONペイロードを返します。各ツールはread-only、destructive、idempotent、open-worldの4つのヒントを宣言します。

| ツール | 機能 |
| :--- | :--- |
| `engine_catalog` | 場所ごとのすべてのエンジン、ボード、シード数、およびその場所に対応する各国ボードを報告します。 |
| `configure_engines` | セーブ済みプロファイルにエンジンとボードの選択を適用します。 |
| `create_profile` | PDFやDOCXの履歴書からYAMLプロフィールを構築し、検証した後に保存します。 |
| `profile_interview_questions` | アシスタントが同じ面接を実施できるように、ウィザードの質問を返します。 |
| `create_profile_from_interview` | 質問IDでキー付けされた面接回答からプロファイルを構築します。 |
| `set_portfolio` | 保存されたプロフィールにポートフォリオのURL、ファイル、またはアイテムリストを添付する。 |
| `run_sweep` | 5段階のパイプラインをバックグラウンドで実行し、結果を確定的な形で保存する。 |
| `get_sweep_status` | 実行中の処理を待機し、その進捗状況を報告する。 |
| `get_jobs` | 現在のセッションで保持されているカードをスコア順に表示します。 |
| `submit_judgments` | カードの決定的な情報をあなたのアシスタントの判断に置き換えます。 |
| `import_jobs` | アシスタントが他の場所で確認したジョブを追加します。 |
| `render_report` | 現在のセッションからカードのPDFをレンダリングします。 |
| `get_results` | ディスクから最新のスウィープ結果を読み取る。 |
| `export_report` | 既存のデータからPDF、PNG、CSV、またはJSON形式のファイルを再構築する。 |
| `clear_history` | あるプロフィールの報告された投稿を忘れてしまう。 |
| `convert_document` | サポートされているドキュメントをPDF形式に変換します。 |
| `convert_docx` | DOCX形式の履歴書をPDFに変換します。|

[MCPツールリファレンス](https://pvega62.github.io/software/ja/docs/sweepy/reference/mcp-tool-reference.md)を参照してください。そこにはすべてのパラメータ、デフォルト、ペイロード、ヒントが一覧表示されています。

## 求人エンジンの選択

アシスタントは`engine_catalog`から開始します。そのツールはインストール状態、認証情報の準備状況、国別カバレッジ、プロファイルの国に対するシード数、およびその場所に対応する各国ボードを報告します。選択は行いません。アシスタントが証拠を検討します。

`configure_engines`はその後、選択内容をセーブ済みプロファイルに書き込みます。`engines`、`boards`、`locale_sites`を受け取り、ファイルが変更される前にすべてのアダプタがプリフライトチェックに合格します。`dry_run`は書き込みを行わずに計画を報告します。

`sources_config`を省略した場合、`create_profile`は組み込みのJobSpyおよび応募者追跡システム（ATS）エンジン、さらに正常にインストールされ有効なデフォルトを持つオプションエンジンを有効にします。このツールは`enabled_engines`と`engines_not_enabled`を返すため、どのエンジンが実行されているか、どのエンジンがまだ設定を要するかを確認できます。

OpenRolesは、指定した企業ボードのみを検索します。何も指定しない場合、`engine_catalog`は読み取る`seeded_boards`を報告します。Sweepyはオプションパッケージを自動的にインストールしません。エンジンの設定、認証情報、または検索制約が必要な場合にのみ、エンジンを明示的に選択してください。

エンジンを明示的に選択する場合は`sources_config`を渡してください。Sweepyは他のエンジンを追加する代わりに、その選択内容を保持します。このJSONは2つのエンジンを選択します：

```json
{
  "enabled": ["jobspy", "openroles"],
  "openroles": {"companies": ["figma", "stripe"]}
}
```

## アメリカ合衆国外で検索を実行する

アシスタントは場所を渡し、Sweepyがそれから国を解決する：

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

場所は3つのルールを設定する：

- **国内ボードがこれを担当しなければなりません。** `locale_sites`はイギリスについて`reed`を受け入れ、ロンドンでの検索については`mcf`を拒否します。なぜならそのボードがシンガポールを担当しているからです。
- **`search.country`が場所を上書きする。** `GB`という名前を持つプロファイルは、位置文字列が曖昧な場合でもそのルートを維持する。
- **タイトル言語は国に従う。** スペイン語セクターの検索では、スペイン語のタイトルが`max_locale_queries`の予算内で送信される。

給与パーサーと英語限定フィルターが他市場での検索を制限する。[ロケールに関する注意事項](https://pvega62.github.io/software/ja/docs/sweepy/locale-caveats.md)にすべての差異が記載されている。

## ウンショットおよびハイブリッドツールフロー

Sweepyは2つのパターンで実行される。アシスタントにどの程度決定させたいかに合致する方を選択してください。

**ウンショットフロー。** あなたのアシスタントがすべてを設定・実行し、エンジンが履歴書キーワードの重複度に基づいて各役職をスコアリングする。

```text
create_profile -> run_sweep -> get_results -> export_report (optional)
```

スキャン結果の確認と補完

```text
run_sweep -> get_jobs -> submit_judgments -> render_report
```

クライアントのタイムアウト後でも、ライブスキャン処理は継続される。`run_sweep`が`sweep_status: "running"`を返した場合、返された`job_id`を使って`get_sweep_status`を呼び出し、`completed`が報告されるまで処理を続ける。その後、`get_jobs`に進む。

:::tip
実用的なレポートを作成するには大規模言語モデル（LLM）は不要です。`run_sweep`ツール単独で決定的フィールドから完全なカードPDFを生成し、ターミナルスイープが出力するものと一致します。
:::

各カードには、2つのスコアラベルのうちの1つが表示されています。

- `NN% KEYWORD OVERLAP`は決定的エンジンから来る。それはあなたの履歴書テキストを各求人投稿と比較する。
- `NN% MATCH`はあなたのアシスタントから来ます。これは、`submit_judgments`を`match_pct`値で呼び出したときに表示されます。

`get_jobs`は、カードの隣に各履歴書トラックの解析済みテキストである`resume_documents`を返します。あなたのアシスタントはそのテキストを求人のATSが解析する方法でスコアリングし、次にパーサーが`concerns`で失う内容を記録します。

## スウィープ処理の結果を確認し、補足情報を追加する

各スウィープ結果を開始セットとして扱い、その後各マッチを求人と照合して検証してください。`run_sweep`の後、`skipped_sources`を確認し、ソースの失敗を報告してください。`get_jobs`を持つ役職をレビューし、その後、アシスタントがLLM判断を提出する前に、各求人をあなたの履歴書および明示された希望条件と比較してください。

アシスタントにウェブツールまたは検索ツールがある場合は、雇用主のキャリアページやそのATS上で有望な役職を検証するよう依頼してください。また、Sweepyが見逃した関連役職を検索することもできます。検証済みかつ重複しない求人を`import_jobs`を通じて追加し、その後`render_report`とともにレポートに含めてください。アシスタントは求人をでっち上げたり、欠落している求人情報を推測で埋めたりしてはなりません。

SweepyのURLチェッカーは、ホストがアクセスをブロックしたり、リクエストにレート制限をかけたり、タイムアウトしたりした場合、一部のURLを未検証のままにします。403または429は求人が期限切れになったことを証明しません。可能であればアクセス可能な雇用主ソースで掲載情報を確認するか、未検証として扱ってください。アシスタントに検索ツールがない場合、またはソースへのアクセスが引き続きできない場合は、結果が不完全である可能性があることを明記してください。エラー後、設定を変更せずに同じスウィープを繰り返すことは避けてください。

## AntigravityまたはClaude Desktopに接続する

クライアントに応じて、`mcp_config.json`または`claude_desktop_config.json`と名付けられたクライアントのMCP設定ファイルにSweepyを追加してください。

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

`/path/to/sweepy`を自分のSweepyフォルダーの絶対パスに置き換えてから、クライアントを再起動してください。登録が完了すると、次のような依頼を行うことができます：

- *"AlexのためにSweepyプロフィールを作成し、ニューヨークでパラリーガルおよびリーガルアシスタントの役職を検索させてください。履歴書は`path/to/resume.pdf`にあります。"*
- *"パラリーガルプロフィールでスウィープを実行し、上位5件のマッチを表示してください。"*
- *"最後の`alex_rivera_paralegal`スイープからPDFを再生成し、コピーを`results/`フォルダに保存してください。"*
- *"`path/to/notes.md`を元のファイルの隣にPDFへ変換する。"*

:::caution[Sweepy フォルダーの外への書き込み]
すべてのライトツールはデフォルトであなたのSweepyフォルダ内に留まります。`SWEEPY_ALLOW_EXTERNAL_WRITES`環境変数を`1`に設定するまで、デスクトップへ保存するリクエストは失敗します。
:::

## VS Codeへの接続

VS Codeは追加の拡張機能なしでMCPサーバーに接続できます。

1. コマンドパレットを開き、`MCP: Add Server`を実行します。
2. **Command (stdio)**を選択し、コマンドとして`python`を入力します。引数として`server.py`の絶対パスを指定します。
3. サーバーに`sweepy`という名前を付け、設定先を選択します。
4. チャットパネルにSweepyのツールが表示されたら、そこからそれらを呼び出します。

ワークスペース固有のファイルについては、`.vscode/mcp.json`をプロジェクトに追加します。VS Codeの形式では、トップレベルの`servers`オブジェクトが使用されます。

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

Sweepyは、Copilot CLI、Claude Code、Antigravity、およびその他スキルを読み取るコマンドラインツール向けに`/sweepy`というスキルを提供しています。このバンドルされたフォルダーを、ご使用のツールのスキルディレクトリにコピーしてください。

```bash title="ターミナル"
cp -r skills/sweepy ~/.claude/skills/sweepy   # adjust to your tool's skills path
```

前のセクションで登録したMCPサーバーを使用して、ツールを再起動してください。このドキュメントでは3つの主要な処理フローについて説明しています。

- 新しいスクレイプを開始するには、まず`create_profile`を呼び出し、その後`run_sweep`を呼び出してください。
- スクレイプの結果を表示するには、トップマッチやプレイブックについては`get_results`を、全カードセットについては`get_jobs`を呼び出してください。
- `export_report`を`formats=["csv"]`と共に呼び出すことで、結果をCSVファイルにエクスポートします。

このスキルには、MCPのサポートがないコマンドラインツールへの代替手段も含まれています。

```bash title="ターミナル"
sweepy --setup                         # interactive profile wizard
sweepy --profile profiles/your_profile.yaml
sweepy --docx resume.docx              # convert a DOCX resume to PDF
sweepy --convert notes.md              # convert any supported document to PDF
```

## 一つのプロンプトですべてを設定する

このプロンプトをコピーし、任意のAIコマンドラインセッションやIDEのチャットに貼り付けてください。

```text
Set up Sweepy on this machine. Complete these steps in order:

1. Clone or download the Sweepy repository.
2. Run `pip install -r requirements.txt` in the repository root.
3. Register `server.py` in the MCP configuration as a stdio server. Use the command `python` and args pointing at `server.py`.
4. Copy the `skills/sweepy` folder into the CLI's skills directory.
```

## プロンプトパターンについてさらに詳しく学ぶ

このリポジトリの[AGENTS.md](https://github.com/pvega62/sweepy/blob/main/AGENTS.md)ファイルには、ツールの順序や各ツールに関するガイダンス、プロンプトパターンが記載されています。このページにあるフローよりも高度な自動化を実現したい場合は、ぜひご覧ください。
