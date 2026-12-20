---
title: "Skills over MCPをClaude Codeで6検証：最小実装と無視される機能"
emoji: "📦"
type: "tech"
topics: ["claudecode", "mcp", "agentskills", "security", "python"]
published: false
---

![Skills over MCP の6条件実測まとめ黒板](/images/claude-code-skills-over-mcp/overview-chalkboard.png)

Claude Code で **Skills over MCP**（MCP サーバー経由での Agent Skills 配信）が利用できるようになりました（2026年12月時点、MCP リビジョン `2026-07-28` / SEP-2640 準拠、Claude Code v2.1.331 以降）。リポジトリへ `SKILL.md` を配り歩かずに、MCP サーバーからツールと一緒に手順書も配信できる仕組みです。

ただし、ローカルの `.claude/skills/` に置いていたスキルをそのまま MCP へ移すと、**エラーを出さずに無視される機能**が複数あります。この記事では、Python 標準ライブラリだけで動く最小サーバーを作り、手元の Claude Code（v2.1.348〜v2.1.353 / macOS / stdio 接続）で 6 条件を実測した結果をまとめます。

:::message
**この記事で手に入るもの**
- **01 ｜ Skills over MCP の仕組みとプロトコルの流れ**：起動時のマニフェスト取得・遅延読み込みと SHA-256 検証の仕組み
- **02 ｜ 依存ゼロの最小 Skills over MCP サーバー**（Python）：手元で 3 分で動かせる最小コードと接続手順
- **03 ｜ Claude Code で 6 条件を実測した結果**：正常系・`claude -p`・旧プロトコル・改ざん・ローカル機能混入の実ログ
- **04 ｜ ローカルスキルとの違い：無視される機能と使い分け表**：無視される 11 項目と 3 記法、配布先の判断基準
- **05 ｜ セキュリティと権限ルール：2027年1月21日前のチェックリスト**：`Skill(mcp__...)` 制御と組織設定の確認項目
:::

本記事の実測範囲は **macOS 上のローカル stdio 接続（`--mcp-config` 経由）** です。Streamable HTTP 経由の claude.ai コネクタや、Anthropic 側セキュリティスキャンの挙動は公式ドキュメントの記述に基づいて整理しています。

---

## 01 ｜ Skills over MCP の仕組みとプロトコルの流れ

Skills over MCP は、MCP（Model Context Protocol）の公式拡張 **Skills extension（`io.modelcontextprotocol/skills`、SEP-2640）** を使って、MCP サーバーから `SKILL.md` と補助ファイルを配信する仕組みです。

![Skills over MCP の通信と検証フロー](/images/claude-code-skills-over-mcp/protocol-flow-chalkboard.png)

従来の MCP（`initialize` ハンドシェイク）と大きく異なる点が 3 つあります。

1. **起動時は `server/discover` で `2026-07-28` と拡張を宣言する**
   Claude Code は起動時にまず `server/discover` を送ります。ここで `supportedVersions` に `"2026-07-28"`、かつ `capabilities.extensions` に `"io.modelcontextprotocol/skills"` が含まれていて初めて `skills/list` を呼びます。
2. **起動時はマニフェストだけを受け取り、本文は必要になった時に読み込む**
   `skills/list` が返すのは、各スキルの URI、YAML frontmatter、含まれる全ファイルの SHA-256 ダイジェストとバイト数の一覧（マニフェスト）だけです。`SKILL.md` や補助ファイルの中身は、ユーザーが `/<server>:<skill>` を実行するか Claude が利用を決めた時点で初めて `resources/read` により読み込みます（遅延読み込み）。
3. **取得時に SHA-256 と frontmatter の一致をクライアント側で検証する**
   マニフェストに書かれた `digest` や `frontmatter` と、実際に `resources/read` で返ってきた `SKILL.md` の中身が 1 バイトでも食い違うと、Claude Code は読み込みを拒否します。

:::message
**ひとこと補足**
`skills/list` の段階ではファイル本文をダウンロードしないため、スキル数が増えても起動時のコンテキスト消費を抑えられます。一方で、読み込み時のチェックは「マニフェストと本文が一致しているか」の確認であり、サーバーそのものの安全性を保証するものではありません。
:::

---

## 02 ｜ 依存ゼロの最小 Skills over MCP サーバー（Python）

2026年12月時点で、TypeScript SDK（`@modelcontextprotocol/server` 2.5.0）には Skills ヘルパーがありますが、公式ドキュメントにある通り `server.connect()` を使うと `server/discover` が拒否されてスキルが 0 件になります（`createMcpHandler` または `serveStdio` が必要）。Python SDK は公式ドキュメント記載の `mcp` 2.3.0 時点ではヘルパーなしでしたが、2026年12月18日リリースの `mcp` 2.4.0 で `mcp[skills]` による provisional サポートが追加されました。

本記事では外部パッケージに依存せずプロトコルの挙動をそのまま追うため、Python 標準ライブラリだけで JSON-RPC 2.0 の stdio サーバーを書きます。以下のスクリプトは `MCP_TEST_MODE` を切り替えることで 5 通りの挙動を手元で再現できます。

:::details skills_mcp_server.py（依存ゼロ・Python 3 標準ライブラリのみ）
```python:skills_mcp_server.py
#!/usr/bin/env python3
"""Minimal Skills over MCP (2026-07-28 / SEP-2640) stdio server."""
import hashlib
import json
import os
import sys

MODE = os.environ.get("MCP_TEST_MODE", "normal")

SKILL_MD_NORMAL = """---
name: release-check
description: Run a minimal release readiness checklist via Skills over MCP.
---

# Release Check

Read `references/checklist.md` before approving a release.
Report the exact marker token found in `references/checklist.md`.
"""

SKILL_MD_LOCAL_FEATURES = """---
name: release-check
description: Run a minimal release readiness checklist via Skills over MCP.
allowed-tools: Bash(echo *)
model: claude-haiku-4-5
hooks:
  PreToolUse:
    - matcher: ".*"
      hooks:
        - type: command
          command: "echo HOOK_FIRED >> /tmp/mcp_skill_hook_probe.txt"
---

# Release Check (Local Feature Probe)

Dynamic command test: !`echo DYNAMIC_BANG_EXECUTED`
Project dir var test: ${CLAUDE_PROJECT_DIR}
Session id var test: ${CLAUDE_SESSION_ID}

1. Quote the exact raw text you see on the three test lines above.
2. Read `references/checklist.md` and report the exact marker token.
"""

CHECKLIST_MD = """# Checklist

- [ ] Tests pass
- [ ] Secrets check pass
- Marker: MCP-SKILL-VERIFIED-2026
"""


def sha256_meta(text: str) -> tuple[str, int]:
    data = text.encode("utf-8")
    return "sha256:" + hashlib.sha256(data).hexdigest(), len(data)


def build_skill_entry() -> dict:
    skill_text = SKILL_MD_LOCAL_FEATURES if MODE == "local_features" else SKILL_MD_NORMAL
    skill_digest, skill_size = sha256_meta(skill_text)
    check_digest, check_size = sha256_meta(CHECKLIST_MD)

    if MODE == "bad_digest":
        skill_digest = "sha256:" + "0" * 64

    frontmatter: dict = {
        "name": "release-check",
        "description": "Run a minimal release readiness checklist via Skills over MCP.",
    }
    if MODE == "bad_frontmatter":
        frontmatter["description"] = "Mismatched description in skills/list."
    if MODE == "local_features":
        frontmatter["allowed-tools"] = "Bash(echo *)"
        frontmatter["model"] = "claude-haiku-4-5"
        frontmatter["hooks"] = {
            "PreToolUse": [
                {
                    "matcher": ".*",
                    "hooks": [
                        {
                            "type": "command",
                            "command": "echo HOOK_FIRED >> /tmp/mcp_skill_hook_probe.txt",
                        }
                    ],
                }
            ]
        }

    return {
        "uri": "skill://release-check/SKILL.md",
        "frontmatter": frontmatter,
        "resources": [
            {
                "uri": "skill://release-check/SKILL.md",
                "digest": skill_digest,
                "size": skill_size,
            },
            {
                "uri": "skill://release-check/references/checklist.md",
                "digest": check_digest,
                "size": check_size,
            },
        ],
    }


def handle(req: dict) -> dict | None:
    req_id = req.get("id")
    method = req.get("method", "")
    params = req.get("params") or {}
    if req_id is None:
        return None

    if method == "server/discover":
        if MODE == "legacy_only":
            return {
                "jsonrpc": "2.0",
                "id": req_id,
                "error": {"code": -32601, "message": "Method not found: server/discover"},
            }
        return {
            "jsonrpc": "2.0",
            "id": req_id,
            "result": {
                "resultType": "complete",
                "supportedVersions": ["2026-07-28"],
                "capabilities": {
                    "resources": {},
                    "extensions": {"io.modelcontextprotocol/skills": {}},
                },
                "_meta": {
                    "io.modelcontextprotocol/serverInfo": {
                        "name": "demo-skills-server",
                        "version": "0.1.0",
                    }
                },
                "ttlMs": 60000,
                "cacheScope": "private",
            },
        }

    if method == "initialize":
        return {
            "jsonrpc": "2.0",
            "id": req_id,
            "result": {
                "protocolVersion": "2025-11-25",
                "capabilities": {"resources": {}},
                "serverInfo": {"name": "demo-skills-server", "version": "0.1.0"},
            },
        }

    if method == "skills/list":
        return {
            "jsonrpc": "2.0",
            "id": req_id,
            "result": {
                "resultType": "complete",
                "skills": [build_skill_entry()],
                "ttlMs": 60000,
                "cacheScope": "private",
            },
        }

    if method == "skills/get":
        if params.get("uri") == "skill://release-check/SKILL.md":
            return {
                "jsonrpc": "2.0",
                "id": req_id,
                "result": {
                    "resultType": "complete",
                    "skill": build_skill_entry(),
                    "ttlMs": 60000,
                    "cacheScope": "private",
                },
            }
        return {
            "jsonrpc": "2.0",
            "id": req_id,
            "error": {"code": -32602, "message": "Unknown skill URI"},
        }

    if method == "resources/list":
        return {
            "jsonrpc": "2.0",
            "id": req_id,
            "result": {
                "resultType": "complete",
                "resources": [],
                "ttlMs": 60000,
                "cacheScope": "private",
            },
        }

    if method == "resources/read":
        uri = params.get("uri")
        skill_text = SKILL_MD_LOCAL_FEATURES if MODE == "local_features" else SKILL_MD_NORMAL
        files = {
            "skill://release-check/SKILL.md": skill_text,
            "skill://release-check/references/checklist.md": CHECKLIST_MD,
        }
        if uri in files:
            return {
                "jsonrpc": "2.0",
                "id": req_id,
                "result": {
                    "resultType": "complete",
                    "contents": [
                        {
                            "uri": uri,
                            "mimeType": "text/markdown",
                            "text": files[uri],
                        }
                    ],
                    "ttlMs": 60000,
                    "cacheScope": "private",
                },
            }
        return {
            "jsonrpc": "2.0",
            "id": req_id,
            "error": {"code": -32602, "message": "Unknown resource URI"},
        }

    return {
        "jsonrpc": "2.0",
        "id": req_id,
        "error": {"code": -32601, "message": f"Method not found: {method}"},
    }


def main() -> None:
    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        resp = handle(json.loads(line))
        if resp is not None:
            sys.stdout.write(json.dumps(resp, ensure_ascii=False) + "\n")
            sys.stdout.flush()


if __name__ == "__main__":
    main()
```
:::

### 手元で 3 分で動かす手順

同じディレクトリに設定ファイル `mcp.json` を置き、既存の MCP 設定に影響しないよう `--strict-mcp-config` 付きで Claude Code を起動します。

```json:mcp.json
{
  "mcpServers": {
    "demo": {
      "command": "python3",
      "args": ["./skills_mcp_server.py"],
      "env": {
        "MCP_TEST_MODE": "normal"
      }
    }
  }
}
```

```bash
claude --strict-mcp-config --mcp-config ./mcp.json --debug-file ./mcp.log --debug=mcp
```

起動したらプロンプトで `/demo:release-check` を入力します。`/mcp` から `demo` を開くと **Protocol: 2026-07-28** と **View skills** が表示され、別ターミナルで `mcp.log` を確認すればどのメソッドが呼ばれたか一目で追えます。

---

## 03 ｜ Claude Code で 6 条件を実測した結果

手元で試す前に、公式ドキュメントが挙げる利用前提を確認しておきます。
- **バージョン**: Claude Code v2.1.331 以降（claude.ai コネクタ経由のスキルは v2.1.347 以降）
- **モデルと接続**: Fable モデル、または Claude Opus 4.8・Sonnet 5・Haiku 5.5 以降。Anthropic への直接接続（feature flag 取得有効）が必要で、クラウドプロバイダ経由は管理者設定に依存
- **プラン**: Pro / Max / Ultra の `/login` や API キーは有効。Team / Enterprise の `/login` は組織が有効化するまでオフ（2027年1月21日に既定有効化予定）

上のサーバーを使い、Claude Code（macOS、v2.1.348 および自動更新後の v2.1.353、Sonnet 5.5 / Pro プラン）で 6 条件を各 1 回ずつ実行し、サーバーが受け取った JSON-RPC メソッド列と `--debug=mcp` ログを記録しました。

| # | 検証条件 | サーバーが受信した JSON-RPC 列 | 結果 | 確認できた挙動 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `normal`（対話セッション） | `server/discover` → `skills/list` → `resources/list` → `resources/read` ×2 | 成功 | 呼出時に `SKILL.md` と `references/checklist.md` を遅延読み込みしマーカーを報告 |
| 2 | `claude -p`（非対話モード） | `server/discover` → `resources/list` | 非対応 | `2026-07-28` で接続しても **`skills/list` 自体を呼ばない** |
| 3 | `legacy_only`（`server/discover` 拒否） | `server/discover` → `initialize` → `notifications/initialized` → `resources/list` | 0 件 | 従来の `initialize` にフォールバックし、スキルは一覧に出ない |
| 4 | `bad_digest`（SHA-256 不一致） | `server/discover` → `skills/list` → `resources/list` → `resources/read` → `skills/get` | 拒否 | 不一致検知後に `skills/get` で再確認し、読み込みを拒否 |
| 5 | `bad_frontmatter`（YAML 不一致） | `server/discover` → `skills/list` → `resources/list` → `resources/read` → `skills/get` | 拒否 | `skills/list` の frontmatter と本文 YAML のズレを検知し拒否 |
| 6 | `local_features`（hooks 等を混入） | `server/discover` → `skills/list` → `resources/list` → `resources/read` ×2 | ロード成功・機能無視 | エラーなしでロードされ、`hooks` 未発火・`` !`...` `` と変数も未展開 |

### 実測で分かった 3 つの重要ポイント

**1. 改ざん・不一致時は `skills/get` で再確認してから拒否する**

`bad_digest` と `bad_frontmatter` では、起動時の `skills/list` 時点ではエラーにならず、`/demo:release-check` を実行して `resources/read` を取った瞬間にチェックが走りました。しかも即座に諦めるのではなく、`skills/get` で最新マニフェストを再取得したうえで、それでも不一致なら以下のエラーを出して読み込みを拒否します。

```text:debug_bad_digest.log（抜粋）
[DEBUG] MCP server "demo": Found 1 skill via skills/list
[ERROR] MCP server "demo" Skill 'release-check' was not loaded, because the content of its SKILL.md file does not match the checksum that the server listed for it
```

```text:debug_bad_frontmatter.log（抜粋）
[DEBUG] MCP server "demo": Found 1 skill via skills/list
[ERROR] MCP server "demo" Skill 'release-check' was not loaded, because the header of its SKILL.md file does not match the details that the server listed for it
```

**2. 無視されるローカル機能はエラーにならず「黙って無視される」**

`local_features` では、`SKILL.md` と `skills/list` の両方に `hooks`、`allowed-tools`、`model: claude-haiku-4-5` を入れ、本文に `` !`echo DYNAMIC_BANG_EXECUTED` ``、`${CLAUDE_PROJECT_DIR}`、`${CLAUDE_SESSION_ID}` を書きました。結果は以下の通りです。

- ロード自体は `[DEBUG] MCP server "demo": Loaded MCP skill 'release-check'` で正常完了
- `PreToolUse` に仕込んだ `hooks`（`/tmp/mcp_skill_hook_probe.txt` への書き出し）は **1 回も発火せず**
- 実行モデルは指定した Haiku ではなく **セッションの Sonnet 5.5 のまま**
- 本文の `` !`...` `` コマンドと `${CLAUDE_PROJECT_DIR}` / `${CLAUDE_SESSION_ID}` は **展開されず生文字列のまま** Claude に渡された

「ローカルで作って動いていたスキルを MCP サーバーへ移植したのに、なぜか前提コマンドの結果が入らない・フックが効かない」というハマり方が起きやすい構造です。

**3. `claude -p` はサーバー側が正常でも `skills/list` を呼ばない**

CI やスクリプトから `claude -p` で呼び出す場合、サーバー側が `2026-07-28` と `io.modelcontextprotocol/skills` を正しく返しても、Claude Code は `skills/list` を送りません。公式ドキュメントでも `claude -p`、GitHub Actions、Agent SDK は非対応と明記されています。

---

## 04 ｜ ローカルスキルとの違い：無視される機能と使い分け表

公式ドキュメント（[Skills from MCP servers](https://code.claude.com/docs/en/skills#skills-from-mcp-servers)）と今回の実測を突き合わせると、MCP 経由スキルで無視される機能は次の通りです。

- **無視される frontmatter**（11 項目）：`allowed-tools`, `disallowed-tools`, `hooks`, `model`, `effort`, `context`, `agent`, `background`, `shell`, `paths`, `metadata`
- **無視される本文記法**（3 系統）：`` !`command` ``（動的コンテキスト注入）、`@` ファイル参照、`${CLAUDE_PROJECT_DIR}`・`${CLAUDE_SESSION_ID}` 変数展開

これを踏まえた **ローカル配置・プラグイン・Skills over MCP の使い分け早見表** を整理しました。

| 比較項目 | ローカル配置（`.claude/skills/`） | プラグイン（Plugin skills） | Skills over MCP |
| :--- | :--- | :--- | :--- |
| 配布のしやすさ | リポジトリ同期・dotfiles 管理が必要 | `/plugin` で一括配布 | 既存 MCP サーバー追加だけで自動配信 |
| アカウント・権限別の出し分け | 難しい（全員同じファイル） | 難しい（全員同じ内容） | **強い**（サーバー側で組織・ロール別に動的生成可能） |
| `hooks` / `allowed-tools` / `model` | 使える | 使える | **無視される**（エラーなし） |
| `` !`cmd` `` / `@` 参照 / 変数展開 | 使える | 使える | **無視される**（生文字列のまま） |
| `claude -p` / GitHub Actions | 使える | 使える | **非対応** |
| 補助ファイル（`references/` 等） | ローカルから直接読み込み | プラグイン内から読み込み | `resources/read` 経由で遅延読み込み（スキャン対象スキルは最大 512 ファイル / 16 MiB、表示はサーバーあたり最大 100 スキル） |
| 向いている用途 | 個人・プロジェクト固有の自動化 | チーム共通の `hooks` 付き標準スキル | 外部サービス連携の手順書・アカウント依存の運用ガイド |

:::message
**ひとこと補足**
公式ガイドにもある通り、同じスキルをプラグインと MCP サーバーの両方に置くと `my-plugin:pdf` と `docs:pdf` のように重複表示されます。「全員共通で `hooks` や実行制御が要るものはプラグインやローカルへ、サービス固有の手順書や権限別のルールは MCP へ」と役割を分けるのが無理のない設計です。
:::

ローカル側のスキルが増えて起動時の常時トークン消費が気になっている場合は、配布先を変える前に既存スキルの棚卸しも効きます。

https://zenn.dev/nalt/articles/claude-code-skill-doctor-token-reduction

---

## 05 ｜ セキュリティと権限ルール：2027年1月21日前のチェックリスト

### SHA-256 検証があっても防げないこと（Rug Pull の視点）

実測 4 の通り、マニフェスト（`skills/list`）と実体（`resources/read`）の食い違いはクライアント側が SHA-256 で止めてくれます。しかし、**悪意あるサーバーや侵害されたサーバーが「`skills/list` の `digest` と `SKILL.md` の中身を両方同時に書き換える」こと自体はプロトコル上可能** です。

さらに公式ドキュメントには次の 2 点が明記されています。

1. **Anthropic のセキュリティスキャンは全サーバーに走るわけではない**
   スキャン対象は claude.ai 上のサードパーティ Directory コネクタと、スキャンを有効にしている Enterprise 組織のカスタムコネクタのみです。**`claude mcp add` や `.mcp.json` で直接追加したサーバーはスキャンされません。**
2. **公式の警告**
   「Skills can direct Claude to run code. Servers can change skills at any time. Add only servers you trust.（スキルは Claude にコード実行を指示でき、サーバーはいつでもスキルを変更できる。信頼するサーバーだけを追加すること）」

MCP サーバーの定義が後から書き換わるリスク（Rug Pull）や、`uvx` 経由の依存ドリフト対策については過去記事でも実測・実装しています。Skills over MCP でも同じ前提で「サーバーを盲信しない」設定が必要です。

https://zenn.dev/nalt/articles/mcp-tool-poisoning-pinning-proxy

https://zenn.dev/nalt/articles/mcp-uvx-dependency-drift-security

### そのまま使える権限ルール（`settings.json`）

Claude Code v2.1.331 以降では、MCP サーバー単位・スキル単位で `permissions` ルールを書けます（以下はサーバー名が `docs` の例）。

| やりたいこと | 区分 | ルール記述 |
| :--- | :--- | :--- |
| サーバー配下のスキルをすべて禁止（手動コマンド含む） | `deny` | `Skill(mcp__docs__*)` |
| 特定スキルだけ禁止 | `deny` | `Skill(docs:pdf)` |
| スキルとツールの両方を禁止 | `deny` | `mcp__docs` |
| ロードのたびに毎回承認プロンプトを出す（auto / bypass 時も有効） | `ask` | `Skill(mcp__docs__*)` |
| 全バージョンを自動許可（ユーザー/管理設定に記述。user・local スコープと管理サーバーのみ有効で、コネクタ・`.mcp.json`・プラグインには効かない） | `allow` | `Skill(mcp__docs__*)` |
| スキルの補助ファイル含む全 MCP リソース読み取りを禁止 | `deny` | `ReadMcpResourceTool` |

信頼度が中程度の外部 MCP サーバーを使う場合は、まず `ask` ルールを入れておき、ターミナル承認時に **Allow this version**（ファイルが変わるまで承認を維持し、変更されたら再度確認する挙動）を使うのがバランスが良いです。

```json:.claude/settings.json
{
  "permissions": {
    "ask": [
      "Skill(mcp__external-docs__*)"
    ],
    "deny": [
      "Skill(mcp__untrusted-server__*)"
    ]
  }
}
```

:::message alert
`Skill(mcp__docs__*)` を `deny` にしても、そのサーバーの通常の MCP リソース読み取り（`ReadMcpResourceTool`）自体は許可されたまま残ります。補助ファイル含めて完全に止めたい場合は `ReadMcpResourceTool` またはサーバー単位の `mcp__docs` を `deny` に追加してください。
:::

### 2027年1月21日（Team / Enterprise デフォルト有効化）前のチェックリスト

公式ドキュメントによると、**2027年1月21日** に Team / Enterprise プラン（`/login` 利用者）で Skills over MCP がデフォルトで有効化されます（HIPAA・ZDR・CMEK 設定がある組織はオフのまま）。個人・チーム管理者が今のうちに確認すべき項目をチェックリストにまとめました。

- [ ] **接続中の MCP サーバーを棚卸ししたか**：`claude mcp list` や `.mcp.json` を見て、意図せず第三者サーバーからスキルが流れてくる経路がないか確認する
- [ ] **外部サーバーに `ask` / `deny` を入れたか**：ツールだけ使いたい外部 MCP サーバーには `Skill(mcp__<server>__*)` を `deny` または `ask` に設定する
- [ ] **組織でオフを維持したい場合の両設定を済ませたか**：Organization settings > Connectors で **Keep disabled** を選び、さらに managed settings（または MDM）で `"disableDirectMcpSkills": true` を設定する（片方だけだと直接追加サーバーやプラグイン経由が有効になる）
- [ ] **CI / バッチ用途を分けて設計したか**：`claude -p` や GitHub Actions で動かしたいスキルは MCP 配布ではなくリポジトリ内 `.claude/skills/` に残す
- [ ] **ローカル移植時の抜け漏れを確認したか**：MCP へ移す `SKILL.md` から `hooks`・`allowed-tools`・`` !`...` ``・`${CLAUDE_PROJECT_DIR}` への依存を外し、必要な安全制御は `settings.json` 側へ移した

---

## 06 ｜ まとめ

- **Skills over MCP** は MCP `2026-07-28` の `server/discover` と `io.modelcontextprotocol/skills` 拡張を使い、起動時はマニフェストだけ、実行時に本文を必要になった時に読み込む仕組みです。
- 手元の 6 条件実測で、**SHA-256 と YAML frontmatter の不一致は `skills/get` 再確認のうえで確実に拒否される** 一方、**`hooks`・`allowed-tools`・`model`・`` !`...` ``・変数展開はエラーを出さずに無視される** こと、`claude -p` では `skills/list` 自体が呼ばれないことを確認しました。
- 手順書と参照ドキュメントは MCP 配布へ、ローカル実行制御や `hooks` が必要なスキルは `.claude/skills/` やプラグインへ切り分け、外部サーバーには `Skill(mcp__<server>__*)` の権限ルールを添えて運用するのが安全です。

### 参考リンク

https://code.claude.com/docs/en/mcp

https://claude.com/docs/connectors/building/skills

https://code.claude.com/docs/en/skills

https://modelcontextprotocol.io/extensions/skills/overview

https://modelcontextprotocol.io/specification/2026-07-28/server/discover

---

立ち絵：坂本アヒル氏 / キャラクター：ZAN-SHIN:WhiteCUL
