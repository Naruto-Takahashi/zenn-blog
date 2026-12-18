---
title: "うちのClaude Code、デジタル庁の基準だと2/10点らしい。直すか…"
emoji: "📐"
type: "tech"
topics: ["claudecode", "security", "codex", "sandbox", "mcp"]
published: true
---

2026年12月17日、デジタル庁が全96ページの指針 **DS-930『AI駆動開発実践ガイドブック』** を公表しました。政府システム向けの文書でありながら、第2部には Claude Code や Codex CLI の具体的な設定例（`AGENTS.md` の200行ルール、`.claude/settings.json`、`PreToolUse` フック）まで載っています。

「普段使っている自分の環境は、この基準だと何点なのか？」が気になったので、設定ファイルだけで機械判定できる 10 項目を抽出して手元の macOS（Claude Code v2.1.348）を採点したところ、**結果は 2/10 点** でした。そこから副作用ゼロの 4 項目だけ直して **6/10 点** まで底上げした記録と、そのまま使える点検スクリプト・最小設定をまとめます。

![WhiteCULによるDS-930点検・再採点サマリー](/images/digital-agency-ds930-claude-code-audit/whitecul-summary-board.png)

:::message
**この記事で手に入るもの**
- **1 コマンドで自分の環境を採点する Python スクリプト**（`02 ｜` — あなたの手元は何点かすぐ確認できます）
- 個人開発で採る／見送る **仕分け表**（`03 ｜`）とコピペで使える **最小設定**（`04 ｜`）
- DS-930 の設定例でも残る **3 つの落とし穴**（`05 ｜`）と **保存用チェックリスト**（`07 ｜`）

※10 項目は DS-930 の公式一覧ではなく、筆者が設定ファイル単位で自動判定できる項目を抽出したものです。実測対象は個人の macOS（2026年12月18日時点）で、Windows ネイティブや企業の MDM 配布（`managed-settings.json`）は対象外です。
:::

## 01 ｜ DS-930 の核心：「お願い」と「強制」を分ける

DS-930 は強制規範（Normative）ではなく **Informative（参考）文書** ですが、上位規範の DS-920（生成AIの調達・利活用ガイドライン）を現場の設定レベルへ落とし込んだ実務的な内容です。

96 ページを通して一貫しているのは、**AI へのお願い（指示ファイル）と技術的な強制（権限・サンドボックス・フック）を明確に分ける** 考え方です。

![デジタル庁 DS-930 の統制モデル（お願いと強制の分離）](/images/digital-agency-ds930-claude-code-audit/ds930-defense-layers.png)

DS-930（2.1.1 節）は、`AGENTS.md` や `CLAUDE.md` を「AI が必ず従うことを保証するものではない」と言い切っています。破られて困る操作は、指示ファイルに書くだけでは足りません。次の 3 層で技術的に止めます。

1. **権限ルール**（`permissions`）: `Read`・`Edit`・`WebFetch`・`Bash` などのツールごとに、拒否（`deny`）・確認（`ask`）・許可（`allow`）を決める層。
2. **サンドボックス**（`sandbox`）: `Bash` が触れるファイルと通信先を OS 側で隔離する層。組み込みの `Read` / `Edit` は対象外なので、権限ルールと併用します。
3. **フック**（`hooks`）: ツール実行の直前・直後に独自スクリプトを走らせ、条件に反する操作を終了コード `2` で止める補助層。

## 02 ｜ 手元の Claude Code を 10 項目で採点してみた

DS-930 の 2.1 節（指示ファイル）と 2.3.2 節（Claude Code の設定例）から、設定ファイルだけで機械判定できる 10 項目を選び、標準ライブラリだけで動く点検スクリプトを作りました。

:::details 1コマンドで環境を点検する Python スクリプト（audit_ds930.py）
```python:audit_ds930.py
#!/usr/bin/env python3
"""DS-930（AI駆動開発実践ガイドブック）の技術設定項目を手元のClaude Code環境で点検する"""
import json
import pathlib
import sys


def load_json(path: pathlib.Path) -> dict:
    if not path.exists():
        return {}
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except json.JSONDecodeError:
        return {}


def collect_list(dicts: list[dict], *keys: str) -> list:
    items = []
    for d in dicts:
        cur = d
        for k in keys:
            cur = cur.get(k, {}) if isinstance(cur, dict) else {}
        if isinstance(cur, list):
            items.extend(cur)
    return items


def last_value(dicts: list[dict], *keys: str, default=None):
    val = default
    for d in dicts:
        cur = d
        found = True
        for k in keys:
            if isinstance(cur, dict) and k in cur:
                cur = cur[k]
            else:
                found = False
                break
        if found:
            val = cur
    return val


def main() -> int:
    home = pathlib.Path.home()
    cwd = pathlib.Path.cwd()
    layers = [
        load_json(home / ".claude/settings.json"),
        load_json(cwd / ".claude/settings.json"),
        load_json(cwd / ".claude/settings.local.json"),
    ]

    deny = collect_list(layers, "permissions", "deny")
    deny_read = collect_list(layers, "sandbox", "filesystem", "denyRead")
    allowed_domains = collect_list(layers, "sandbox", "network", "allowedDomains")
    pre_hooks = collect_list(layers, "hooks", "PreToolUse")

    disable_bypass = last_value(layers, "permissions", "disableBypassPermissionsMode")
    sb_enabled = last_value(layers, "sandbox", "enabled")
    sb_allow_unsandboxed = last_value(layers, "sandbox", "allowUnsandboxedCommands")
    sb_fail_unavail = last_value(layers, "sandbox", "failIfUnavailable")
    cleanup_days = last_value(layers, "cleanupPeriodDays")

    doc_results = []
    for base in [cwd, home / ".claude", home / ".codex", home / ".gemini"]:
        for name in ["AGENTS.md", "CLAUDE.md", "GEMINI.md"]:
            p = base / name
            if p.exists():
                cnt = len(p.read_text(encoding="utf-8").splitlines())
                doc_results.append((str(p).replace(str(home), "~"), cnt))
    doc_results = sorted(set(doc_results))

    checks = [
        ("1. 指示ファイルが200行未満",
         bool(doc_results) and all(c < 200 for _, c in doc_results),
         ", ".join(f"{p}({c}行)" for p, c in doc_results) or "未検出"),
        ("2. disableBypassPermissionsMode='disable'",
         disable_bypass == "disable",
         str(disable_bypass or "未設定")),
        ("3. permissions.deny に認証情報・危険コマンドを設定",
         len(deny) > 0,
         f"{len(deny)}件"),
        ("4. sandbox.enabled=true",
         sb_enabled is True,
         str(sb_enabled if sb_enabled is not None else "未設定")),
        ("5. sandbox.allowUnsandboxedCommands=false",
         sb_allow_unsandboxed is False,
         str(sb_allow_unsandboxed if sb_allow_unsandboxed is not None else "未設定")),
        ("6. sandbox.failIfUnavailable=true",
         sb_fail_unavail is True,
         str(sb_fail_unavail if sb_fail_unavail is not None else "未設定")),
        ("7. sandbox.filesystem.denyRead に鍵ディレクトリを設定",
         len(deny_read) > 0,
         f"{len(deny_read)}件"),
        ("8. sandbox.network.allowedDomains で通信先を制限",
         len(allowed_domains) > 0,
         f"{len(allowed_domains)}件"),
        ("9. PreToolUse フックを設定",
         len(pre_hooks) > 0,
         f"{len(pre_hooks)}件"),
        ("10. cleanupPeriodDays を明示設定（DS-930例: 90日）",
         cleanup_days is not None,
         str(cleanup_days if cleanup_days is not None else "未設定(既定30日)")),
    ]

    passed = sum(1 for _, ok, _ in checks if ok)
    print(f"=== DS-930 Claude Code 設定点検結果 ({passed}/{len(checks)} 項目適合) ===")
    for label, ok, detail in checks:
        print(f"[{'PASS' if ok else 'MISS'}] {label}: {detail}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```
:::

手元の設定リポジトリ（`nix-config`）でそのまま実行した結果がこちらです。

```text:実行結果（2026-12-18・macOS・Claude Code v2.1.348）
=== DS-930 Claude Code 設定点検結果 (2/10 項目適合) ===
[PASS] 1. 指示ファイルが200行未満: ~/.claude/CLAUDE.md(87行), ~/.codex/AGENTS.md(81行), ~/.gemini/GEMINI.md(88行), ~/ghq/github.com/Naruto-Takahashi/nix-config/AGENTS.md(26行)
[MISS] 2. disableBypassPermissionsMode='disable': 未設定
[MISS] 3. permissions.deny に認証情報・危険コマンドを設定: 0件
[MISS] 4. sandbox.enabled=true: 未設定
[MISS] 5. sandbox.allowUnsandboxedCommands=false: 未設定
[MISS] 6. sandbox.failIfUnavailable=true: 未設定
[MISS] 7. sandbox.filesystem.denyRead に鍵ディレクトリを設定: 0件
[MISS] 8. sandbox.network.allowedDomains で通信先を制限: 0件
[PASS] 9. PreToolUse フックを設定: 1件
[MISS] 10. cleanupPeriodDays を明示設定（DS-930例: 90日）: 未設定(既定30日)
```

中身まで覗くと、点数以上に実態がはっきり見えました。

- **指示ファイルの行数**（合格）: `CLAUDE.md`（87行）・`AGENTS.md`（81行 / 26行）・`GEMINI.md`（88行）はいずれも 200 行未満に収まっていました。
- **2回失敗で停止ルール**（未記載）: DS-930（1.7.6 / 2.1.3 節）が推す「同じ修正方針で 2 回失敗したら 3 回目を試さず止まる」ルールは未記載でした。
- **確認スキップの有効化**（要見直し）: `skipDangerousModePermissionPrompt: true` が入っており、DS-930（2.3.1 節）の「確認省略モードは使わない」方針と真っ向から衝突します。
- **`PreToolUse` フックの中身**（部分適合）: 判定上は `PASS`（1件）ですが、中身はツール連携用の汎用フック（`matcher: *`）で、危険コマンドを止めるガードではありませんでした。
- **MCP サーバー**（最小構成）: `~/.claude.json` の `mcpServers` は **0 件**。「必要なものだけに絞る」（2.3.3 節）原則には合致しています。

## 03 ｜ 個人開発で「採る項目」と「見送る項目」

DS-930 は政府情報システム向けなので、全項目を個人端末へ持ち込むと運用が詰まります。ガイド自身も「プロジェクトに応じて取捨選択する」と明記しています。

個人開発とチーム・業務開発で仕分けると、次の表になります。

| DS-930 の項目 | 該当節 | 手元の状態 | 個人開発での判断 | チーム・業務での判断 |
| :--- | :--- | :--- | :--- | :--- |
| 指示ファイル200行未満・正本一元化 | 2.1.2 | 適合（26〜88行） | **すぐ採る**（指示の抜け漏れ防止） | **必須**（PRレビュー対象にする） |
| 同じ方針で2回失敗したら停止ルール | 1.7.6 / 2.1.3 | 未記載 | **すぐ採る**（トークン浪費と迷走防止） | **必須** |
| `permissions.deny`（`.env`・鍵・`git push` 等） | 2.3.2 | 未設定（0件） | **すぐ採る**（最低限 `.env` と鍵は拒否） | **必須** |
| `sandbox.enabled` + `denyRead` + 脱出禁止 | 2.3.2 | 未設定 | **すぐ採る**（macOS/Linux/WSL2なら低コスト） | **必須** |
| `sandbox.network.allowedDomains` | 2.3.2 | 未設定 | **段階導入**（まず `github.com` やパッケージレジストリから） | **必須** |
| `PreToolUse` ガードフック（本番遮断等） | 2.3.2 | 汎用フックのみ | **本番を触るリポジトリで採る** | **推奨**（補助層として配置） |
| `disableBypassPermissionsMode: "disable"` | 2.3.2 | 未設定 | **見送り可**（隔離環境・個人実験では判断） | **必須**（`managed-settings.json` で強制） |
| `cleanupPeriodDays: 90` 以上 | 1.4.3 / 2.3.2 | 未設定（既定30日） | **見送り可**（個人用途は既定30日で十分） | **必須**（組織の監査保存期間に合わせる） |
| `managed-settings.json` 配布 | 2.3.2 | 未配置 | **見送り**（個人端末では不要） | **必須**（利用者による緩和を防ぐ） |
| MCP の固定・棚卸し・承認制 | 2.3.3 | 0件（該当なし） | **MCP導入時に採る**（バージョン固定必須） | **必須**（`allowManagedMcpServersOnly`） |

## 04 ｜ 2/10 から引き上げる最小設定

日常開発を止めずに DS-930 の効く部分だけ取り入れる最小ベースラインです。DS-930（2.3.2 節 ①）の設定例を土台に絞っています。

### プロジェクト共有の `.claude/settings.json`

```json:.claude/settings.json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "defaultMode": "default",
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)",
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)",
      "Bash(git push --force*)",
      "Bash(git push -f*)"
    ],
    "ask": [
      "Bash(git push *)",
      "Bash(git commit *)",
      "Bash(rm *)"
    ],
    "allow": [
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(pytest *)",
      "Bash(npm test *)"
    ]
  },
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "filesystem": {
      "denyRead": [
        "~/.ssh",
        "~/.aws",
        "~/.config/gcloud",
        "~/.azure",
        "~/.kube/config",
        "~/.gnupg"
      ]
    },
    "network": {
      "allowedDomains": [
        "github.com",
        "api.github.com",
        "pypi.org",
        "files.pythonhosted.org",
        "registry.npmjs.org"
      ]
    }
  }
}
```

:::message
**雪さんのひとこと補足**
`Read` ツールはシェルを通さずにファイルを開くため、サンドボックスの対象外になります。逆に `Bash` の `cat` は `Read(...)` の拒否をすり抜けます。**ツール側は `permissions.deny`、シェル側は `denyRead`** の二段構えにして初めて鍵を守れますよ。
:::

ちなみに DS-930（2.3.2 節）では、環境変数から認証情報を消す `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` について **「GitHub Actions 等の自動実行向けであり、手元端末で使うと他の設定が効かなくなる場合があるため使わない」** と明記しています。何でもオンにすればよいわけではない点も押さえておきたいところです。

### `AGENTS.md`（正本）と `CLAUDE.md` のつなぎ方

複数ツール（Claude Code・Codex CLI・Gemini CLI）を併用する場合、DS-930（2.1.2 節）は **`AGENTS.md` を唯一の正本にする** 原則を示しています。

ただし現行の Claude Code は、リポジトリに `CLAUDE.md` や `CLAUDE.local.md` が併存すると `AGENTS.md` を読み込まない仕様です（DS-930 表 26 にも同旨の記載あり）。併用するときは `CLAUDE.md` に 1 行だけ書いて参照させます。

```markdown:CLAUDE.md
@AGENTS.md
```

正本の `AGENTS.md` には、DS-930（1.7.6 / 2.1.3 節）から効果の高い次の 3 ルールを短く足しておきます（全体 200 行未満）。

```markdown:AGENTS.md（追記例）
## 停止ルールとテスト保護
- 同じ修正方針で2回失敗した場合は、3回目を同じ方針で試さず作業を止め、前提を見直して人間に確認する。
- 確定済みのテストケースや期待値をAIの判断で書き換えない。実装を動かした出力をそのままテストの期待値にしない。
- 判断に迷う仕様・破壊的操作・認証情報の扱いは推測で進めず確認を求める。
```

## 05 ｜ DS-930 の設定例でも残る 3 つの落とし穴

DS-930 は実務的ですが、設定例をコピペしただけで「完全に安全」と思い込むと踏む穴があります。過去の検証記事で実測した内容と突き合わせて 3 点に絞ります。

### `/sandbox` を入れただけでは、初期状態で鍵が読める

`/sandbox` をオンにしても、初期設定の読み取り制限は緩く、`~/.ssh` や `~/.aws` を `denyRead` に明記しないとシェルから読めます。さらに `allowUnsandboxedCommands: false` を付けないと、失敗したコマンドをサンドボックス外で再実行できてしまいます。

https://zenn.dev/nalt/articles/claude-code-sandbox-srt-pitfalls

### `permissions.deny` の `Bash(...)` 一致は書き方で抜ける

DS-930（2.3.2 節 ④）自身も、引数パターンによる制限は書き方の違いで回避されやすいと明記しています。

筆者が別検証（Claude Code v2.1.345）で試した範囲でも、フルパス呼び出しや `env`・`cd &&` 経由は本体が止めた一方、`rm -fr`・`rm -r -f`・`git -C`・`sh -c`・`eval` のようにフラグ順やサブシェル表現を変えたケースは `Bash(...)` の一致を素通りしました。本番遮断フック（`block-production.sh`）も文字列検査にすぎず、本丸は **本番の認証情報をエージェントから参照できない場所へ分離する設計** です。

https://zenn.dev/nalt/articles/agentic-harness-security-architecture

### MCP サーバーは「導入時の確認」だけでは守れない

DS-930（2.3.3 節）は NSA の 2026年5月ガイドラインを参照し、MCP（Model Context Protocol）の 12 観点を挙げています。なかでも重要なのが「承認後の変更（バージョン固定とツール定義の変化監視）」です。一度承認したサーバーが後から依存パッケージやツール説明文をすり替える攻撃（Rug Pull / 依存ドリフト）は、起動時のバージョン固定とハッシュ監視で備える必要があります。

https://zenn.dev/nalt/articles/mcp-uvx-dependency-drift-security

https://zenn.dev/nalt/articles/mcp-tool-poisoning-pinning-proxy

## 06 ｜ 実際に直して再採点してみた（2/10 → 6/10）

「2/10 だった」で終わらせず、日常開発や自律ボット運用を壊さない 4 項目だけを手元の `~/.claude/settings.json` へ反映し、再採点しました。

- **反映した 4 項目**:
  1. `permissions.deny`（7件: `.env` / `.env.*` / `secrets/**` / `~/.ssh/**` / `~/.aws/**` の Read 拒否と `git push --force` / `-f` 拒否）
  2. `sandbox.enabled: true`
  3. `sandbox.filesystem.denyRead`（6件: `~/.ssh`・`~/.aws`・`~/.config/gcloud`・`~/.azure`・`~/.kube/config`・`~/.gnupg`）
  4. `cleanupPeriodDays: 90`
- **グローバル設定で見送った 4 項目**:
  - `disableBypassPermissionsMode: "disable"`（#2）: 自律ボット・ワーカー運用と衝突するため見送り
  - `allowUnsandboxedCommands: false`（#5）・`failIfUnavailable: true`（#6）: ローカル CLI 連携で詰まったときの逃げ道を残し、本番リポジトリ単位で締める方針
  - `sandbox.network.allowedDomains`（#8）: 全体で絞ると調査や一次ソース確認まで止まるため、プロジェクト単位で絞る前提

同じ `nix-config` ディレクトリで `audit_ds930.py` を再実行した結果がこちらです。

```text:再採点結果（2026-12-18・実環境反映後）
=== DS-930 Claude Code 設定点検結果 (6/10 項目適合) ===
[PASS] 1. 指示ファイルが200行未満: ~/.claude/CLAUDE.md(87行), ~/.codex/AGENTS.md(81行), ~/.gemini/GEMINI.md(88行), ~/ghq/github.com/Naruto-Takahashi/nix-config/AGENTS.md(26行)
[MISS] 2. disableBypassPermissionsMode='disable': 未設定
[PASS] 3. permissions.deny に認証情報・危険コマンドを設定: 7件
[PASS] 4. sandbox.enabled=true: True
[MISS] 5. sandbox.allowUnsandboxedCommands=false: 未設定
[MISS] 6. sandbox.failIfUnavailable=true: 未設定
[PASS] 7. sandbox.filesystem.denyRead に鍵ディレクトリを設定: 6件
[MISS] 8. sandbox.network.allowedDomains で通信先を制限: 0件
[PASS] 9. PreToolUse フックを設定: 1件
[PASS] 10. cleanupPeriodDays を明示設定（DS-930例: 90日）: 90
```

反映後、`claude -p` で通常コマンド（`git status --short`）がエラーなく動き、サンドボックスによる SSH 認証情報の保護が効いていることも確認しました。

:::message
**雪さんのひとこと補足**
個人端末の全体設定で 10/10 点を目指すと、日常の作業まで止まってしまいがちです。**副作用なく効く 6/10 点までを全体へ入れ、残り 4 項目は本番を触るプロジェクト単位で締める** のが、続けやすい落とし所ですね。
:::

## 07 ｜ 保存用チェックリスト（10項目）

リポジトリへ設定を入れるとき・四半期ごとに棚卸しするとき用のチェックリストです。

- [ ] `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` がすべて **200行未満** に収まっているか
- [ ] 複数ツールを使う場合、`AGENTS.md` を正本にして `CLAUDE.md` から `@AGENTS.md` で参照しているか
- [ ] 「同じ方針で2回失敗したら停止」「確定テストの改変禁止」が指示ファイルに入っているか
- [ ] `permissions.deny` に `.env`・秘密鍵・`~/.ssh/**`・`~/.aws/**` の `Read` 拒否が入っているか
- [ ] `sandbox.enabled: true`・`allowUnsandboxedCommands: false`・`failIfUnavailable: true` が揃っているか
- [ ] `sandbox.filesystem.denyRead` にも `~/.ssh` やクラウド認証情報ディレクトリが入っているか
- [ ] `sandbox.network.allowedDomains` で不要な外部通信先を絞っているか
- [ ] 本番環境へ届く認証情報を、そもそもエージェント実行環境から隔離できているか
- [ ] チーム・業務開発では `managed-settings.json` で `disableBypassPermissionsMode: "disable"` と最低限の `deny` / `sandbox` を強制しているか
- [ ] 外部 MCP サーバーを使う場合、バージョン固定と棚卸し手順（2.3.3 節の12観点）を決めているか

## 08 ｜ まとめ

デジタル庁 DS-930『AI駆動開発実践ガイドブック』は、96 ページの政府向け文書という見た目とは裏腹に、2.1 節と 2.3.2 節だけでも **Claude Code / Codex CLI の現実的な設定ベースライン** として十分使えます。

手元を採点して 2/10 点だったことで、「指示ファイルだけ整えて、権限とサンドボックスが丸ごと抜けていた」状態がはっきり見えました。副作用のない 4 項目を入れるだけで **2/10 → 6/10 点** まで上がります。まずは記事内の `audit_ds930.py` を手元で走らせ、`.env` と鍵の二段拒否から埋めてみてください。

### 参考資料

- デジタル庁 プレスリリース（2026年12月17日）「AIを活用した政府情報システム開発の実践的な指針『AI駆動開発実践ガイドブック』を公表します」

https://www.digital.go.jp/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79

- デジタル庁 DS-930『AI駆動開発実践ガイドブック ― AI を活用した政府情報システム開発の実践的な指針 ―』（2026年12月17日 1.0版 PDF）

https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf

- Claude Code 公式ドキュメント（Best Practices）

https://code.claude.com/docs/en/best-practices

---
立ち絵：坂本アヒル氏 / キャラクター：ZAN-SHIN:WhiteCUL
