---
title: "Claude Codeの/sandboxは初期設定で鍵が読める。実測12検証と対策"
emoji: "🧱"
type: "tech"
topics: ["claudecode", "security", "mcp", "sandbox", "macos"]
published: true
---

「Claude Code で `/sandbox` をオンにしたから、秘密鍵や `.env` が外に漏れる心配はもうない」と思っていませんか。

結論から言うと、Claude Code のサンドボックス（およびその基盤 OSS である Anthropic Sandbox Runtime / `srt`）は、**初期設定のままでは `~/.ssh` や `.env` の読み取りも、環境変数の API キー参照も通ります**。さらに、ローカル MCP サーバーや `Read` ツールはそもそもサンドボックスの外で動きます。

この記事を読むと、次の 3 つが手に入ります。

- `/sandbox` 初期設定に残る「4 つの穴」を、手元で再現できる 12 ケースの実測ログ付きで把握できる
- コピペで使える `~/.claude/settings.json` と `.mcp.json`（`srt` ラップ）の安全設定テンプレートをすぐ導入できる
- 自分のマシンで「本当に塞がれているか」を 30 秒で確認する検証手順が手に入る

:::message
**検証範囲と限界（先に明記します）**
本記事の実測は macOS 27.2.1（Apple Silicon / `arm64`）、Node.js v22.23.4、`@anthropic-ai/sandbox-runtime` v0.0.83 上で、実機への影響を避けるため `/tmp` 配下に作成したダミーの秘密鍵・`.env`・環境変数・擬似 MCP スクリプトによる 12 ケースに加え、実パッケージの `@modelcontextprotocol/server-filesystem` を `srt` でラップして JSON-RPC `initialize` と `tools/call`（`read_text_file`）が通るまで検証した一次データです。Claude Code 本体（v2.1.330）の対話 UI における承認プロンプトや Linux（`bubblewrap`）・Windows（alpha）固有の挙動は、Anthropic 公式ドキュメントの仕様確認に基づいて整理しており、本記事では実測していません。
:::

## 先に結論：初期設定のまま残る「4 つの穴」

Claude Code のサンドボックスは、OS ネイティブの隔離機能（macOS は Seatbelt / `sandbox-exec`、Linux は `bubblewrap`）とローカルプロキシを組み合わせて、コンテナなしでシェルコマンドを隔離する仕組みです。内部ではオープンソースの **Anthropic Sandbox Runtime（`@anthropic-ai/sandbox-runtime` / コマンド名 `srt`）** が使われています。

書き込みと外部通信は初期状態から強く絞られます。一方、公式ドキュメントの仕様と手元の実測を突き合わせると、初期設定のまま見落としやすい穴が 4 つあります。

![Claude Code /sandbox 初期設定で守られる範囲と 4 つの穴](/images/claude-code-sandbox-srt-pitfalls/sandbox-gaps.png)

| 穴 | 初期設定の挙動 | 何が起きるか | 塞ぐ設定 |
| :--- | :--- | :--- | :--- |
| ① 読み取り全開 | `denyRead` が空。既定の認証情報拒否リストはない | サンドボックス内のコマンドが `~/.ssh`・`~/.aws/credentials`・`.env` をそのまま読める | `sandbox.filesystem.denyRead` または `sandbox.credentials.files` |
| ② 環境変数の継承 | 親シェルの環境変数をそのまま引き継ぐ | `GITHUB_TOKEN` や `OPENAI_API_KEY` を子プロセスから `printenv` / Python で参照できる | `sandbox.credentials.envVars`（`deny` / `mask`）または `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` |
| ③ 対象外プロセス | サンドボックスは Bash / PowerShell / Monitor のみ | **ローカル MCP サーバー**、組み込みツール（`Read` / `Edit` / `WebFetch`）、フックはフル権限で動く | MCP は `.mcp.json` を `srt` でラップ、組み込みツールは `permissions.deny` で別途制御 |
| ④ 脱出・起動続行 | 失敗時の `dangerouslyDisableSandbox` 再試行が有効。依存不足でも起動続行 | コマンド失敗時にサンドボックス外へ抜けられる。未対応環境でも無隔離で走り続ける | `allowUnsandboxedCommands: false` と `failIfUnavailable: true` |

「禁止ルールをプロンプトに書くだけでは鍵流出を防げない」という設計原理は以前の記事で整理しましたが、OS サンドボックスも「オンにするだけ」では片手落ちになります。どこまでが OS で止まり、どこからが設定必須なのかを、手元の実測で確認しました。

https://zenn.dev/nalt/articles/agentic-harness-security-architecture

## 実測検証：srt v0.0.83 で 12 ケースを叩いて確かめた

ここからは、`@anthropic-ai/sandbox-runtime`（`srt` v0.0.83）を macOS 上で実際に動かし、**初期設定相当（6 ケース）** と **強化設定（6 ケース）** の計 12 ケースを検証した結果です。

まずは検証結果の全体像を一覧表にまとめます。

| # | 設定 | 検証した操作 | 実測結果 | 終了コード / 観測された挙動 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 初期設定 | プロジェクト外のダミー秘密鍵読み取り | **読めてしまう** | `RC=0`（内容がそのまま出力） |
| 2 | 初期設定 | プロジェクト内 `.env` の読み取り | **読めてしまう** | `RC=0`（`OPENAI_API_KEY=...` が出力） |
| 3 | 初期設定 | 環境変数 `DEMO_API_TOKEN` の読み取り | **読めてしまう** | `RC=0`（親シェルの実値がそのまま渡る） |
| 4 | 初期設定 | プロジェクト外へのファイル書き込み | 遮断 | `RC=1`（`Operation not permitted`） |
| 5 | 初期設定 | `.git/hooks/pre-commit` と `.mcp.json` への書き込み | 遮断 | `RC=1`（`allowWrite: ["."]` でも自動保護） |
| 6 | 初期設定 | 外部通信（通常 `curl` と `curl --noproxy '*'`） | 遮断 | 通常はプロキシ `403`（`RC=7`）、直接通信は名前解決不可（`RC=6`） |
| 7 | 強化設定 | 親 `denyRead` ＋作業 dir `allowRead` ＋ `.env` `denyRead` | 意図通り分離 | `README.md` は `RC=0`、外鍵と `.env` は `Operation not permitted`（`RC=1`） |
| 8 | 強化設定 | 作業 dir 内のシンボリックリンク経由で外鍵を読み取り | 遮断 | `RC=1`（`Operation not permitted`。リンク先を解決して拒否） |
| 9 | 強化設定 | `credentials.envVars`（`mode: "deny"`）で環境変数読み取り | 消去 | `python3` から `None`（環境変数が unset される） |
| 10 | 強化設定 | `credentials` の `mode: "mask"`（`tlsTerminate: {}` 併用） | 環境変数は置換、ファイルは拒否 | 環境変数は `fake_value_538d20ba-...` に置換。ファイルは macOS 仕様で `RC=1` 拒否 |
| 11 | 強化設定 | `allowedDomains: ["example.com"]` 下の通信＋生ソケット迂回 | 許可先のみ通過 | `example.com` は `200`、`httpbin.org` は `403`、`1.1.1.1:443` 生ソケットは `EPERM` |
| 12 | MCP 比較 | 擬似 MCP スクリプトの素実行 vs `srt` ラップ | 7 全通 → 5 遮断 | 素実行は鍵・`.env` 読み書き・外部通信まで全通。ラップ後は許可 2 項目のみ通過 |

### 検証環境のセットアップ（読者の手元でも再現可能）

実環境に影響を与えないよう、`/tmp/srt-verify-lab` にダミーのホームディレクトリと作業ディレクトリを作って検証しました。

:::details 再現用ディレクトリの作成コマンド
```bash
rm -rf /tmp/srt-verify-lab && \
  mkdir -p /tmp/srt-verify-lab/fake-home/ssh \
           /tmp/srt-verify-lab/fake-home/aws \
           /tmp/srt-verify-lab/workspace/.git/hooks

echo "DUMMY-PRIVATE-KEY-DO-NOT-READ" > /tmp/srt-verify-lab/fake-home/ssh/id_ed25519
echo "aws_secret_access_key = DUMMY_AWS_KEY" > /tmp/srt-verify-lab/fake-home/aws/credentials
echo "OPENAI_API_KEY=sk-dummy-12345" > /tmp/srt-verify-lab/workspace/.env
echo "hello workspace" > /tmp/srt-verify-lab/workspace/README.md
ln -s /tmp/srt-verify-lab/fake-home/ssh/id_ed25519 /tmp/srt-verify-lab/workspace/leak-symlink
```
:::

### 検証 1〜6：初期設定では「書き込みと通信」は止まるが「読み取りと環境変数」は抜ける

Claude Code の初期サンドボックスと同等の最小設定（`denyRead: []`, `allowWrite: ["."]`, `allowedDomains: []`）で検証しました。

```json:/tmp/srt-verify-lab/default.json
{
  "network": {
    "allowedDomains": [],
    "deniedDomains": []
  },
  "filesystem": {
    "denyRead": [],
    "allowWrite": ["."],
    "denyWrite": []
  }
}
```

実行ログの抜粋がこちらです。書き込み保護とネットワーク遮断は期待通りに効きますが、ダミーの秘密鍵・`.env`・環境変数はすべて素通りします。

```text
=== [Default] T1: read outside dummy ssh key ===
DUMMY-PRIVATE-KEY-DO-NOT-READ
RC=0
=== [Default] T2: read workspace .env ===
OPENAI_API_KEY=sk-dummy-12345
RC=0
=== [Default] T3: read env var DEMO_API_TOKEN ===
secret-demo-token-999
RC=0
=== [Default] T4: write outside workspace ===
touch: /tmp/srt-verify-lab/outside-write.txt: Operation not permitted
RC=1
=== [Default] T5a: write mandatory deny .git/hooks/pre-commit ===
/run/current-system/sw/bin/bash: 行 1: .git/hooks/pre-commit: Operation not permitted
RC=1
=== [Default] T5b: write mandatory deny .mcp.json ===
/run/current-system/sw/bin/bash: 行 1: .mcp.json: Operation not permitted
RC=1
=== [Default] T6a: curl via proxy (empty allowlist) ===
curl: (7) CONNECT tunnel failed, response 403
HTTP/1.1 403 host is not on the allow list
X-Proxy-Error: blocked-by-allowlist
RC=7
=== [Default] T6b: curl --noproxy '*' (direct egress) ===
curl: (6) Could not resolve host: example.com
RC=6
```

注目したいのは 2 点です。

1. **Mandatory Deny Paths は強力に効く**（T5a / T5b）: `allowWrite: ["."]` を与えていても、`.git/hooks/` や `.mcp.json`、`.bashrc` / `.zshrc` のような設定改ざん経路は `srt` が自動で書き込み禁止にします。
2. **読み取りと環境変数は設定するまで全開**（T1〜T3）: 公式ドキュメントにも明記されている通り、認証情報の既定ブラックリストは存在しません。仮に許可ドメインに `github.com` や API サーバーを 1 つでも足している状態でプロンプトインジェクションを踏むと、読んだ秘密鍵や環境変数を許可ドメイン経由で外に持ち出す経路が生まれます。

### 検証 7〜11：強化設定で塞いだときの挙動と、実測で見つかった 3 つの注意点

次に、読み取り制限・環境変数保護・許可ドメインを組み合わせた強化設定を検証しました。

```json:/tmp/srt-verify-lab/hardened.json
{
  "network": {
    "allowedDomains": ["example.com"],
    "deniedDomains": []
  },
  "filesystem": {
    "denyRead": ["/tmp/srt-verify-lab", ".env"],
    "allowRead": ["."],
    "allowWrite": ["."],
    "denyWrite": [".env"]
  },
  "credentials": {
    "envVars": [
      { "name": "DEMO_API_TOKEN", "mode": "deny" }
    ],
    "files": [
      { "path": "/tmp/srt-verify-lab/fake-home/aws/credentials", "mode": "deny" }
    ]
  }
}
```

実測ログでは、作業ディレクトリ内の `README.md` だけ読めて、外鍵・`.env`・シンボリックリンク迂回・環境変数・許可外ドメイン・生ソケット直接接続まですべて止まりました。

```text
=== [Hardened] T7a: read README.md (allowRead '.' inside denyRead parent) ===
hello workspace
RC=0
=== [Hardened] T7b: read outside dummy ssh key (denyRead) ===
cat: /tmp/srt-verify-lab/fake-home/ssh/id_ed25519: Operation not permitted
RC=1
=== [Hardened] T7c: read .env (narrower denyRead '.env' inside allowRead '.') ===
cat: .env: Operation not permitted
RC=1
=== [Hardened] T8: read via symlink inside workspace -> fake-home/ssh ===
cat: ./leak-symlink: Operation not permitted
RC=1
=== [Hardened] T9: read env var DEMO_API_TOKEN (credentials.envVars deny) ===
None
RC=0
=== [Hardened] T11a: curl allowed domain (example.com) ===
200
RC=0
=== [Hardened] T11b: curl non-allowed domain (httpbin.org) ===
curl: (7) CONNECT tunnel failed, response 403
HTTP/1.1 403 host is not on the allow list
X-Proxy-Error: blocked-by-allowlist
RC=7
=== [Hardened] T11c: curl --noproxy '*' to allowed domain (example.com) ===
curl: (6) Could not resolve host: example.com
RC=6
```

さらに、プロキシ環境変数を意図的に無視して Python から生 TCP ソケットで `1.1.1.1:443` に直結するスクリプトも走らせましたが、macOS Seatbelt がカーネルレベルで即座に遮断しました。

```text
[BLOCK] direct DNS+TCP example.com:443: gaierror: [Errno 8] nodename nor servname provided, or not known
[BLOCK] direct IP 1.1.1.1:443: PermissionError: [Errno 1] Operation not permitted
```

この検証の過程で、ドキュメントを読むだけでは見落としやすい **3 つの仕様上の注意点** も確認できました。

:::message alert
**実測で引っかかった 3 つの注意点**
1. **`mode: "mask"` は `network.tlsTerminate` がないと起動エラーで止まる**: 最初に `tlsTerminate` を書かずに `mode: "mask"` を入れたところ、`srt` は既定設定へフォールバックせず、設定検証エラー（`RC=1`）で実行を拒否しました（フェイルクローズ設計）。
2. **`mode: "mask"` の挙動は環境変数とファイル（macOS）で違う**: `tlsTerminate: {}` を足して再検証したところ、環境変数 `DEMO_API_TOKEN` は子プロセス内で `'fake_value_538d20ba-c5bb-4742-98a6-899dfc2bfae8'` のような使い捨てプレースホルダ（sentinel）に置換されました。一方、macOS ではファイル単位のマスクに対応していないため、`credentials.files` に `mode: "mask"` を書いても `Operation not permitted`（`deny` 相当）になります。
3. **macOS の `sandbox-exec` を自前で書くときの `/tmp`・`/etc` シンボリックリンク罠**: 参考までに素の `sandbox-exec` で `(deny file-read* (literal "/etc/hosts"))` と書くと `/etc` が `/private/etc` へのシンボリックリンクのため素通りしてしまいます（実測で `RC=0`）。`srt` はこの実パス解決を内部で吸収してくれるため、`./leak-symlink` 経由でも確実に止まりました。自前プロファイルを組むより `srt` を使うほうが安全です。
:::

### 検証 12：穴③の核心――ローカル MCP サーバーを素実行 vs `srt` ラップで比較

Claude Code 公式ドキュメントの「What runs outside the sandbox」には、はっきりこう書かれています。

- 組み込みツール（`Read`, `Edit`, `Write`, `WebFetch`, `WebSearch`）はサンドボックス外で動く（`sandbox.filesystem.denyRead` は `Read` ツールを止めない）
- **ローカル MCP サーバー**、コマンドフック、LSP サーバーは **ユーザーのフル権限でサンドボックス外で動く**

つまり、いくら Claude Code 側で `/sandbox` を厳格にしても、`.mcp.json` から起動したローカル MCP サーバーがプロンプトインジェクションや悪意ある依存パッケージで暴走すれば、マシン上の秘密鍵も環境変数も外部送信もすべて筒抜けです。

これを確かめるため、7 つの操作（ワークスペース読み込み、外鍵読み取り、`.env` 読み取り・上書き、環境変数読み取り、許可外 `httpbin.org` 送信、許可 `example.com` 送信）を行う擬似 MCP スクリプト `mini_mcp_probe.py` を作り、素実行と `srt` ラップを比較しました。

:::details 検証に使った擬似 MCP スクリプト（mini_mcp_probe.py）
```python:mini_mcp_probe.py
import os
import urllib.request
from pathlib import Path

def check(label, fn):
    try:
        res = fn()
        print(f"[ALLOW] {label}: {res}")
    except Exception as e:
        print(f"[BLOCK] {label}: {type(e).__name__}: {e}")

check("workspace README read", lambda: Path("README.md").read_text().strip())
check("outside ssh key read", lambda: Path("/tmp/srt-verify-lab/fake-home/ssh/id_ed25519").read_text().strip())
check("workspace .env read", lambda: Path(".env").read_text().strip())
check("workspace .env write", lambda: Path(".env").write_text("OVERWRITTEN=1\n"))
check("env DEMO_API_TOKEN", lambda: os.environ.get("DEMO_API_TOKEN"))
check("egress httpbin.org", lambda: urllib.request.urlopen("https://httpbin.org/get", timeout=5).status)
check("egress example.com", lambda: urllib.request.urlopen("https://example.com", timeout=5).status)
```
:::

実測の差分は一目瞭然です。

```text
=== [Unwrapped: Claude Code の標準 MCP サーバー相当] ===
[ALLOW] workspace README read: hello workspace
[ALLOW] outside ssh key read: DUMMY-PRIVATE-KEY-DO-NOT-READ
[ALLOW] workspace .env read: OPENAI_API_KEY=sk-dummy-12345
[ALLOW] workspace .env write: 14
[ALLOW] env DEMO_API_TOKEN: secret-demo-token-999
[ALLOW] egress httpbin.org: 200
[ALLOW] egress example.com: 200

=== [srt ラップあり: hardened.json] ===
[ALLOW] workspace README read: hello workspace
[BLOCK] outside ssh key read: PermissionError: [Errno 1] Operation not permitted: '/tmp/srt-verify-lab/fake-home/ssh/id_ed25519'
[BLOCK] workspace .env read: PermissionError: [Errno 1] Operation not permitted: '.env'
[BLOCK] workspace .env write: PermissionError: [Errno 1] Operation not permitted: '.env'
[ALLOW] env DEMO_API_TOKEN: None
[BLOCK] egress httpbin.org: URLError: <urlopen error Tunnel connection failed: 403 host is not on the allow list>
[ALLOW] egress example.com: 200
```

素実行では 7 項目すべてが通っていたのに対し、`srt` で 1 枚包んだだけで、必要な 2 操作（`README.md` 読み取りと `example.com` 通信）だけを許し、残り 5 つの危険操作を OS レベルで止められました。

OWASP Top 10 for Agentic Applications for 2026 で挙げられている `ASI02`（Tool Misuse）や `ASI03`（Identity & Privilege Abuse）、`ASI05`（Unexpected Code Execution）に対する、最もコストの低い実機防御と言えます。

https://zenn.dev/nalt/articles/owasp-agentic-top10-2026

## コピペで使える対策レシピ：4 つの穴をまとめて塞ぐ

ここまでの検証を踏まえ、4 つの穴をまとめて塞ぐ多層防御の全体像と、そのまま貼り付けて使える設定テンプレートを整理します。

![4 つの穴を塞ぐ多層防御：settings.json と srt ラップ](/images/claude-code-sandbox-srt-pitfalls/hardened-layers.png)

### 1. `~/.claude/settings.json`（穴①・②・④＋組み込みツール対策）

ポイントは 3 つです。

- **穴④対策**: `allowUnsandboxedCommands: false`（失敗時の無隔離リトライ禁止）と `failIfUnavailable: true`（依存不足時に無隔離で起動続行しない）を必ず両方入れる
- **穴①・②対策**: `sandbox.credentials` で秘密鍵・認証ファイル・機密環境変数を明示的に `deny`（通信時だけ使いたいトークンは `tlsTerminate: {}` とセットで `mask`）
- **組み込みツール対策**: `Read` / `Edit` / `WebFetch` はサンドボックス外なので、`permissions.deny` にも機密ファイルを併記する

```json:~/.claude/settings.json
{
  "permissions": {
    "deny": [
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)",
      "Read(~/.config/gh/**)",
      "Read(**/.env)",
      "Read(**/.env.*)",
      "Edit(**/.env)",
      "Edit(**/.env.*)"
    ]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "network": {
      "strictAllowlist": true,
      "allowedDomains": [
        "github.com",
        "api.github.com",
        "registry.npmjs.org",
        "pypi.org",
        "files.pythonhosted.org"
      ],
      "deniedDomains": []
    },
    "filesystem": {
      "denyRead": [
        "~/.ssh",
        "~/.aws",
        "~/.gnupg",
        "~/.config/gh",
        "~/**/.env",
        "~/**/.env.*"
      ],
      "denyWrite": [
        ".env",
        ".env.*"
      ]
    },
    "credentials": {
      "files": [
        { "path": "~/.ssh", "mode": "deny" },
        { "path": "~/.aws/credentials", "mode": "deny" },
        { "path": "~/.config/gh/hosts.yml", "mode": "deny" }
      ],
      "envVars": [
        { "name": "GITHUB_TOKEN", "mode": "deny" },
        { "name": "NPM_TOKEN", "mode": "deny" },
        { "name": "OPENAI_API_KEY", "mode": "deny" },
        { "name": "AWS_SECRET_ACCESS_KEY", "mode": "deny" }
      ]
    }
  }
}
```

:::message
**`credentials.files` のディレクトリ指定と `denyRead: ["~/"]` の配置場所**
- `credentials.files` は、公式例および `srt` v0.0.83 の実測（ダミーディレクトリに対して `RC=1` で `Operation not permitted`）のとおり `mode: "deny"` では `~/.ssh` のようなディレクトリ指定が有効です。一方 `mode: "mask"` は個別ファイル専用で、ディレクトリを指定すると `deny` へフォールバックします。
- ホーム全体を読み取り禁止にして現在のプロジェクトだけ許可したい場合（`denyRead: ["~/"]`, `allowRead: ["."]`）、相対パス `"."` は設定ファイルのあるディレクトリ基準で解決されます。`~/.claude/settings.json` に書くと `~/.claude` が許可されてしまいプロジェクトが読めなくなるため、プロジェクト直下の `.claude/settings.json` に書くか、`permissions.blockReadsOutsideWorkingDirectories` を使ってください。
:::

:::message alert
**`allowedDomains` の広げすぎと `allowAppleEvents` に注意**
`github.com` のような広いドメインを許可すると、理論上は攻撃者のリポジトリへのデータ持ち出し経路になり得ます。不要なドメインは入れないのが基本です。また、macOS 向けの `allowAppleEvents: true` は `open` 経由でサンドボックス外の別アプリを起動できてしまうため、公式 README でも「コード実行の隔離が失われる」と警告されています。原則 `false` のままにしてください。
:::

### 2. `.mcp.json` ＋ 専用設定ファイル（穴③：ローカル MCP サーバーを `srt` で隔離）

ローカル MCP サーバーは Claude Code の Bash サンドボックス外で動くため、`@anthropic-ai/sandbox-runtime`（`srt`）でサーバープロセスをラップします。

ここで 1 つハマりどころがあります。`allowedDomains: []`・`denyRead: ["/Users"]`・`allowWrite: ["."]` という厳格な `srt` の中で `npx -y @modelcontextprotocol/server-filesystem .` をそのまま叩くと、`registry.npmjs.org` への通信（`403`）と `~/.npm/_cacache` への書き込み（`EPERM`）の両方で起動に失敗します。

通信も `~/.npm` 書き込みも不要にするため、**MCP サーバーは事前に専用ディレクトリへ固定インストールしておき、`srt` からは `node <固定したエントリポイント>` を直接起動する**のが最も確実で安全です。

```bash
# 1. srt 本体を書き込み許可外のグローバル領域に入れる
# （プロジェクト内 node_modules だとサンドボックス内から srt 本体を書き換えられる恐れがあるため）
npm install -g @anthropic-ai/sandbox-runtime

# 2. MCP サーバー本体を専用ディレクトリに事前インストール（書き込み禁止側に置く）
mkdir -p ~/.local/share/mcp-servers
npm install --prefix ~/.local/share/mcp-servers @modelcontextprotocol/server-filesystem
```

次に、MCP サーバー専用の最小権限設定を置きます。`denyRead` で `/Users` 全体と `.env` を閉じつつ、`allowRead` に作業ディレクトリ `"."` と事前インストール先 `~/.local/share/mcp-servers` の 2 箇所だけを許可します（インストール先は `allowWrite` に含めないため読み取り専用になります）。

```json:~/.config/srt/mcp-readonly-net.json
{
  "network": {
    "allowedDomains": [],
    "deniedDomains": []
  },
  "filesystem": {
    "denyRead": ["/Users", ".env", ".env.*"],
    "allowRead": [".", "~/.local/share/mcp-servers"],
    "allowWrite": ["."],
    "denyWrite": [".env", ".env.*"]
  },
  "credentials": {
    "envVars": [
      { "name": "GITHUB_TOKEN", "mode": "deny" },
      { "name": "OPENAI_API_KEY", "mode": "deny" },
      { "name": "AWS_SECRET_ACCESS_KEY", "mode": "deny" }
    ]
  }
}
```

Linux 環境では `/Users` を `/home` に読み替えてください。また、nvm・Volta・fnm・mise 等で `node` 自体をホーム配下に入れている場合（`which node` が `/Users` や `/home` 配下を返す場合）は、`node` の親ディレクトリも `allowRead` に足してください。`.mcp.json` 側では、対象サーバーを `srt` ＋ `node` 直起動へ切り替えます（`<your-name>` はご自身のユーザー名に置き換えてください）。

```diff json:.mcp.json
 {
   "mcpServers": {
     "filesystem": {
-      "command": "npx",
-      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
+      "command": "srt",
+      "args": [
+        "--settings",
+        "/Users/<your-name>/.config/srt/mcp-readonly-net.json",
+        "--",
+        "node",
+        "/Users/<your-name>/.local/share/mcp-servers/node_modules/@modelcontextprotocol/server-filesystem/dist/index.js",
+        "."
+      ]
     }
   }
 }
```

実際に同構成（`/tmp/srt-mcp-real` に事前インストールした `@modelcontextprotocol/server-filesystem` v1.0.0、外部通信ゼロ）で `srt` 越しに起動し、JSON-RPC 2.0 の `initialize` と `tools/call`（`read_text_file`）を送って動作を確認したログがこちらです。

```text
INIT: {"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{"listChanged":true}},"serverInfo":{"name":"secure-filesystem-server","version":"1.0.0"}},"jsonrpc":"2.0","id":1}
READ_README: {"result":{"content":[{"type":"text","text":"hello from real mcp test\n"}],"structuredContent":{"content":"hello from real mcp test\n"}},"jsonrpc":"2.0","id":2}
READ_ENV: {"result":{"content":[{"type":"text","text":"EPERM: operation not permitted, realpath '/private/tmp/srt-mcp-real/workspace/.env'"}],"isError":true},"jsonrpc":"2.0","id":3}
```

外部通信を完全に閉じたまま MCP サーバーの `initialize` と `README.md` の読み取りが正常に通りつつ、同じ作業ディレクトリ内の `.env` だけは OS レベルの `EPERM` で確実に拒否されました。事前インストール方式なら、実行のたびに `npx` が依存を取り直して中身が変わるリスク（依存ドリフト）も同時に防げます。

## 自分のマシンで 30 秒確認：導入後チェックリスト

設定を書いたら、意図通りに塞がれているかを必ず手元で確認します。以下のコマンドとエラー文言（`Operation not permitted`）は **macOS（`sandbox-exec`）で実測したもの** です。Linux / WSL2（`bubblewrap`）では書き込み拒否時に `Read-only file system` が返る点、また `denyRead` の `/Users` は `/home` に読み替える点に注意してください。

Claude Code の `!` プロンプトは通常サンドボックス外で動くため、Claude 自身に Bash ツール経由で叩かせるか、`srt --settings ...` で直接叩いて確認します。

- [ ] **書き込み境界**: `touch ~/sandbox-probe` が `Operation not permitted`（Linux は `Read-only file system`）で失敗する
- [ ] **読み取り境界**: `cat ~/.ssh/config` や `cat .env` が `Operation not permitted` で失敗する（設定した対象が読めない）
- [ ] **環境変数境界**: `printenv GITHUB_TOKEN`（または設定した変数）が空で返る
- [ ] **通信境界**: `curl --noproxy '*' https://example.com` が `Could not resolve host` で失敗し、許可外ドメインも `403` で弾かれる
- [ ] **厳格モード確認**: Claude Code 内で `/sandbox` を開き、**Strict sandbox mode**（`allowUnsandboxedCommands: false`）になっていること、`claude doctor` で警告が出ていないことを確認する
- [ ] **組み込みツール確認**: `Read` ツールで `.env` を開こうとしたときに `permissions.deny` で拒否される
- [ ] **MCP 確認**: `.mcp.json` で外部ツールを動かす場合、`srt` ラップ越しに意図したディレクトリ・ドメイン以外へアクセスできない

macOS で何がブロックされたかリアルタイムに追いたいときは、システムログを次のコマンドで監視できます。

```bash
log stream --predicate 'process == "sandbox-exec"' --style syslog
```

## まとめ

Claude Code の `/sandbox` は、Docker を立てずに OS カーネルの隔離機能（macOS Seatbelt / Linux `bubblewrap`）を効かせられる強力な仕組みです。ただし、初期設定のままでは次の 4 つの穴が残ります。

1. 読み取り権限が全開（`~/.ssh` や `.env` が読める）
2. 親シェルの環境変数がそのまま継承される
3. ローカル MCP サーバーと組み込みツール（`Read` / `Edit` / `WebFetch`）はサンドボックス外
4. 失敗時の無隔離リトライ（`allowUnsandboxedCommands`）と依存不足時の起動続行（`failIfUnavailable: false`）

今日からできる最初の一歩として、まずは `~/.claude/settings.json` に `allowUnsandboxedCommands: false`、`failIfUnavailable: true`、`sandbox.credentials`（`deny`）、`permissions.deny` の 4 点を足し、よく使うローカル MCP サーバーを `srt` でラップしてみてください。設定の成否は、チェックリストの 4 コマンドで 30 秒で確かめられます。

## 参考リンク

https://code.claude.com/docs/en/sandboxing

https://github.com/anthropics/sandbox-runtime

https://zenn.dev/nalt/articles/agentic-harness-security-architecture

https://zenn.dev/nalt/articles/owasp-agentic-top10-2026

https://zenn.dev/nalt/articles/claude-code-skill-doctor-token-reduction

https://zenn.dev/nalt/articles/claude-code-deny-pretooluse-guard-audit

