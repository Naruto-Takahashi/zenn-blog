---
title: "MCPのuvx固定が5週間で15通りに変化。依存ドリフトを止めるロック手順"
emoji: "📌"
type: "tech"
topics: ["mcp", "security", "claudecode", "python", "uv"]
published: true
---

Claude Code や Cursor の設定ファイルに `uvx mcp-server-xxx==1.2.3` とバージョンを書いたから、自分の MCP サーバーは安全だと思っていませんか。

実はトップレベルのバージョンを固定しても、キャッシュの破棄や環境の再構築が起きるタイミングで裏側の依存ライブラリが PyPI から新しく解決され、中身が入れ替わることがあります。セキュリティ企業 Corelight の調査では、設定を一切変えていない MCP サーバーが5週間で15通りの異なる依存関係セットで動作していました。

この記事では、なぜ `uvx` のバージョン固定が効かないのかを仕組みから解説し、手元の `.mcp.json` を点検して `uv run --frozen` 等で依存関係を完全にロックする手順をまとめます。なお、本記事はローカルで実行する Python 製 MCP サーバーの依存関係固定に焦点を当てており、サーバー自体の脆弱性やリモート MCP の認証設計は対象外とします。

## なぜ `uvx` のバージョン固定が効かないのか

結論から言うと、`uvx` はコマンド用の一時環境を構築する際、親パッケージのバージョンだけを見て、その下流にある「推移的依存関係（Transitive Dependencies）」を当時の最新基準で解決するからです。通常時はキャッシュされた環境を再利用しますが、環境再構築や別マシンでの実行、キャッシュ更新のタイミングで PyPI から下流パッケージが引き直されます。

料理に例えるなら、「メニュー名とレシピ本（親パッケージのバージョン）」だけ固定しても、実際に使う「スパイスや調味料（下流のライブラリ）」を仕入れ直しや新規開店のたびに別のロットで買ってくるようなものです。メインの料理名は同じでも、中身の安全性は環境によって変わってしまいます。

![uvx の版固定が効かない仕組みと uv.lock 固定の違い](/images/mcp-uvx-dependency-drift-security/uvx-drift-mechanism.png)

### Corelight の調査で確認された「依存関係ドリフト」の実態

2026年11月に公開された Corelight の James Lagermann 氏による調査では、静的バージョン指定や Git コミット指定を行っている公開 MCP サーバーを検証した結果、23件の公開 MCP サーバーで同種の問題が見つかり管理者に通知されたとして、深刻な「依存関係ドリフト（Dependency Drift）」の実態を明らかにしました。

代表的な検証例では、設定を1文字も変更していない MCP サーバーが、わずか5週間の間に**15通りもの異なる依存関係セット**で起動していました。全69パッケージのうち23個が動的にバージョン変化しており、その中には暗号処理ライブラリ、JWT（JSON Web Token）パーサー、そして MCP SDK 自体も含まれていました。

```text:症状のイメージ（※各バージョン番号は仕組みを説明するための仮の例です）
設定ファイル: "args": ["mcp-example==1.2.3"]  <- ここは固定されているように見える
   │
   ├─ 1週目: mcp-sdk 1.1.0 / cryptography 43.0.1
   ├─ 3週目: mcp-sdk 1.2.0 / cryptography 44.0.0  <- 環境再構築時に知らないうちに更新
   └─ 5週目: もし下流パッケージに悪意ある版が紛れ込むと、そのまま実行される
```

:::message
`uvx` は「単発の CLI ツールを手軽に試す」ために設計されたランナーです。リポジトリ内に `uv.lock` が存在していても、`uvx pkg==1.2.3` のように PyPI パッケージ名で呼び出す場合はロックファイルが参照されず、公開レジストリから依存関係が解決されます。
:::

## MCPサーバーの依存ドリフトが招くAPIキー流出リスク

「通常の Python CLI ツールでも同じでは？」と思うかもしれません。しかし、MCP（Model Context Protocol）サーバーには一般の開発ツールよりもはるかに危険な特徴が2つあります。

1. **高権限な認証情報を環境変数で直接渡している**
   MCP サーバーはデータベース、GitHub、Slack、社内ツールへの橋渡し役です。そのため、設定ファイルの `env` 欄に API キーやアクセストークンを丸ごと渡して起動するのが一般的です。
2. **AI エージェントがセッションのたびに頻繁にプロセスを起動する**
   人間がたまに手動で叩く CLI と違い、AI コーディングツールはセッションのたびに MCP サーバーを自動で立ち上げます。新規マシンでのセットアップやキャッシュ更新の機会も多く、もし PyPI の下流パッケージが数時間だけ乗っ取られる（タイポスクワッティングやアカウント侵害など）と、その短い窓を突かれて認証情報を抜き取られるリスクが高まります。

ローカル環境であっても、入口のパッケージ名だけ固定して安心するのは危険です。

## 自分の `.mcp.json` を点検する3つのチェックポイント

対策に移る前に、まずは自分の Claude Code（`.mcp.json` や `~/.claude.json`）や Cursor（`.cursor/mcp.json`）の設定を開き、次の3点に当てはまる箇所がないか確認してみてください。

- **`uvx` や `npx` で直接外部パッケージを起動している**
  `--from` や `==` でバージョンを指定していても、ロックファイルなしで起動していれば推移的依存が動く可能性があります。
- **Git のブランチ名やタグ名（`@main` や `@v1.0.0`）で指定している**
  タグは後から付け替え（force push）が可能です。不変な識別子ではありません。
- **広範な権限のトークンや不要な環境変数を `env` に渡している**
  読み取り専用で済む処理に、書き込み・管理者権限のある API キーを渡していると、侵害時の被害範囲が一気に広がります。

:::details 補足：ローカル環境の実際の依存パッケージとバージョンを確認する方法
記事後半の手順でローカルに環境を固定したあと、実際にどのパッケージがどのバージョンで入っているかは `uv tree --frozen` や `uv pip list` で確認できます。

```bash:terminal
# uv.lock に基づく依存ツリーを確認する（clone したディレクトリ内で実行）
uv tree --frozen

# 特定の仮想環境にインストールされた全パッケージとバージョンを確認する
uv pip list --python .venv/bin/python
```
:::

## `uvx` 依存ドリフトを止める実践ロック対策4選

ここからは、今日から手元の設定ファイルに適用できる具体的なロック対策を4つのステップで紹介します。

![ローカル MCP サーバーを守る4つの実践ステップ](/images/mcp-uvx-dependency-drift-security/mcp-lock-architecture.png)

### 1. リポジトリを手元に clone し、コミット SHA で固定する

`uvx` で外部から解決させるのをやめ、信頼できるリポジトリをローカルに `git clone` して、中身を確認したコミットハッシュ（40桁の SHA）にチェックアウトします。これにより、少なくとも自分が確認したコードと `uv.lock` の組み合わせを固定できます。

```bash:terminal
# 例: 作業用ディレクトリに clone して特定のコミット SHA に固定する
mkdir -p ~/.local/mcp-servers
git clone https://github.com/example-org/example-mcp-server.git ~/.local/mcp-servers/example-mcp
cd ~/.local/mcp-servers/example-mcp
git checkout <確認済みの40桁コミットSHA>
```

### 2. `uv run --frozen --offline` でロックファイルを強制する

`uv.lock` が同梱されているリポジトリであれば、`uvx` ではなく `uv run --frozen --offline` を使って起動します。先に一度だけ `uv sync --frozen` で依存関係をローカルへ同期しておけば、以降の MCP 起動時にはネットワークへの問い合わせを完全に遮断できます。

まずは事前準備として、対象ディレクトリで環境を同期します。

```bash:terminal
cd ~/.local/mcp-servers/example-mcp
uv sync --frozen
```

次に、`.mcp.json` の設定を書き換えます。

```json:.mcp.json（変更前：uvx による動的解決）
{
  "mcpServers": {
    "example": {
      "command": "uvx",
      "args": ["example-mcp-server==1.2.3"],
      "env": {
        "EXAMPLE_API_KEY": "your-secret-key"
      }
    }
  }
}
```

```json:.mcp.json（変更後：uv run --frozen --offline で完全固定）
{
  "mcpServers": {
    "example": {
      "command": "uv",
      "args": [
        "run",
        "--directory",
        "/Users/yourname/.local/mcp-servers/example-mcp",
        "--frozen",
        "--offline",
        "--no-env-file",
        "example-mcp-server"
      ],
      "env": {
        "EXAMPLE_API_KEY": "your-readonly-key"
      }
    }
  }
}
```

変更後では、起動コマンドの固定に合わせて `env` のトークンも広範な権限のキー（`your-secret-key`）から読み取り専用の最小権限キー（`your-readonly-key`）へ見直しています（詳細は次の対策3で触れます）。

手元の `uv 0.13.4` で最小の検証プロジェクト（`pyproject.toml`＋`uv.lock`）を作成して試したところ、`uv sync --frozen` の実行後に `uv run --frozen --offline --no-env-file` がネットワーク通信なしで起動することを確認しています。

:::message
`--frozen` は `uv.lock` の更新を禁止してそのまま使うフラグ、`--offline` はネットワークアクセスを禁止してローカルキャッシュのみを使うフラグです。この2つを組み合わせることで、起動時に PyPI へ見に行く挙動を根本から止められます。
:::

### 3. 最小権限の `env` 設定と `UV_ENV_FILE` 対策

`uv run` はデフォルトでは `.env` ファイルを自動で読み込みませんが、親シェルやプロファイル側で環境変数 `UV_ENV_FILE` が設定されている場合は `.env` を読み込みます。念のため `--no-env-file` フラグを付けておけば、`UV_ENV_FILE` が設定された環境でも意図しない `.env` の読込を遮断できます（手元の `uv 0.13.4` でも `UV_ENV_FILE=.env` 指定時に `--no-env-file` で読込がブロックされることを確認済みです）。

また、`.mcp.json` の `env` ブロックに渡すトークン自体も、可能であれば「読み取り専用スコープ」「有効期限付き」「特定リポジトリ限定」の最小権限トークンに切り替えてください。

### 4. `uv.lock` がないツールはハッシュ付きロック生成かコンテナで隔離する

もし使いたい MCP サーバーのリポジトリに `uv.lock` が用意されていない場合は、自分でハッシュ付きの要件ファイルを生成して仮想環境へ固定インストールするか、Docker コンテナ内に環境を閉じ込めるのが確実です。

```bash:terminal
# 1. pyproject.toml からハッシュ付きのロックファイルを自前で生成する（依存パッケージのみ出力される）
uv pip compile pyproject.toml --generate-hashes -o requirements.lock

# 2. 専用の仮想環境を作り、依存パッケージをハッシュ検証付きでインストールする
uv venv .venv
uv pip install --python .venv/bin/python --require-hashes -r requirements.lock

# 3. 依存を再解決させずに、MCP サーバー本体だけを同じ .venv にインストールする
uv pip install --python .venv/bin/python --no-deps .
```

`uv pip compile pyproject.toml` の出力には依存パッケージしか含まれないため、手順2の時点では `.venv/bin/example-mcp-server` が生成されません。手順3の `--no-deps .` で本体だけを後から入れることで、ハッシュ固定済みの依存関係を崩さずに起動コマンドを作成できます（手元の `uv 0.13.4` で最小の検証プロジェクトを使い、手順1〜3の実行と `.venv/bin/example-mcp-server` の直接起動まで確認済みです）。

ハッシュ検証付きで `.venv` と起動バイナリを作成できたら、`.mcp.json` では `uvx` を使わず作成した仮想環境内のバイナリを直接指定して起動します。

```json:.mcp.json（uv.lock がない場合：固定済み .venv から直接起動）
{
  "mcpServers": {
    "example": {
      "command": "/Users/yourname/.local/mcp-servers/example-mcp/.venv/bin/example-mcp-server",
      "env": {
        "EXAMPLE_API_KEY": "your-readonly-key"
      }
    }
  }
}
```

さらに機密性の高い環境で動かす場合は、ローカルの `~/.ssh` や `~/.aws` に触れないよう、コンテナに最小限のディレクトリだけをマウントして起動する構成をおすすめします。

## この対策で守れる範囲と、まだ残るリスク（限界）

`uv run --frozen --offline` とコミット SHA 固定を導入すれば、「何も設定を変えていないのに下流の依存パッケージがすり替わる」という依存関係ドリフトは防げます。

一方で、以下のリスクはこの対策だけでは防げないため、別レイヤーの注意が必要です。

- **そもそも採用したコミット自体に悪意あるコードが含まれている場合**
  導入前・アップデート前に差分を確認する手間は省けません。
- **プロンプトインジェクションによるツール誤用**
  依存関係が安全でも、外部の Issue や Web ページを読んだ AI が、正当な MCP ツール経由で意図しない操作をするリスクは残ります。ツール呼び出し時の承認（Human-in-the-Loop）や権限制限と組み合わせて運用してください。

:::message alert
「公式っぽい名前だから」「スター数が多いから」という理由だけで、いきなりホスト環境へのフルアクセス権を持つ MCP サーバーを動かすのは避けてください。特に新規導入時は、まず小さな権限・テスト用データから試すのが安全です。
:::

## まとめ：今日から変える最初の一歩

`uvx` は開発を素早く始めるにはとても便利な道具ですが、API キーやローカル権限を預ける MCP サーバーの常時運用においては、「親の版を固定しても中身が変わる」という盲点があります。

すべてを一度に変える必要はありません。まずは今日、自分の `.mcp.json` を開いて**「一番強い API キーや認証情報を渡している MCP サーバー」を1つだけ選び**、`uvx` 直呼びから `git clone` ＋ `uv run --frozen --offline --no-env-file` へ切り替えてみてください。それだけで、知らないうちに下流パッケージを踏み抜くリスクを大きく減らせます。

### 参考文献

https://corelight.com/blog/mcp-server-supply-chain-risk

https://www.helpnetsecurity.com/2026/11/13/corelight-mcp-server-supply-chain/

### 関連記事

- **MCP ツール定義の改ざん検知**: 承認後にツール説明やスキーマが書き換わる Rug Pull を SHA-256 固定プロキシで止める実装と10検証です。

https://zenn.dev/nalt/articles/mcp-tool-poisoning-pinning-proxy

- **サンドボックス隔離の実測と対策**: Claude Code の `/sandbox` 初期設定で秘密鍵が読めてしまう挙動と、読み取り拒否の設定手順です。

https://zenn.dev/nalt/articles/claude-code-sandbox-srt-pitfalls

- **知能と権限の分離設計**: プロンプトの禁止ルールに頼らず、ハーネス側で認証情報と実行権限を切り離す3原則です。

https://zenn.dev/nalt/articles/agentic-harness-security-architecture

