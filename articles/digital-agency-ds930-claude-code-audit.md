---
title: "うちのClaude Code、デジタル庁の基準だと2/10点らしい。直すか…"
emoji: "📐"
type: "tech"
topics: ["claudecode", "security", "codex", "sandbox", "mcp"]
published: false
---

2026年12月17日、デジタル庁が全96ページの指針 **DS-930『AI駆動開発実践ガイドブック』** を公表しました。政府情報システム向けでありながら、第2部には Claude Code や Codex CLI の具体的な設定例（`AGENTS.md` の200行ルール、`.claude/settings.json` の JSON 例、`PreToolUse` フック、5種類のチェックリスト）まで踏み込んで書かれています。

「普段使っている自分の環境は、この基準にどれくらい合っているのか？」を確かめるため、DS-930 の 2.1・2.3.2 節から設定ファイルだけで機械判定できる10項目を独自に抽出し、2026年12月18日時点で手元の macOS 環境（Claude Code v2.1.348）を点検したところ、**適合したのは 10 項目中 2 項目だけ** でした。

:::message
**この記事で手に入るもの（検証範囲：2026年12月18日時点・macOS・Claude Code v2.1.348）**
- DS-930（全96ページ）の 2.1・2.3.2 節から筆者が抽出した、設定ファイルで機械判定できる **10項目** の要点
- 自分の環境を1コマンドで点検できる **Python 点検スクリプト**（標準ライブラリのみ・実機動作確認済み）
- 個人開発で **すぐ採る項目／チーム導入で必須の項目／個人端末では見送る項目** の仕分け表
- コピペで使える最小 `.claude/settings.json` と、DS-930 の設定例でも残る落とし穴

※本記事の「10項目」は DS-930 の公式一覧ではなく、2.1・2.3.2 節から設定ファイル単位で自動判定できる項目を筆者が選んだものです。また、点検は個人の macOS 端末が対象で、Windows ネイティブ環境（Claude Code のサンドボックス非対応）や、企業の MDM 等による `managed-settings.json` の一括配布は実測対象外としています。
:::

## DS-930『AI駆動開発実践ガイドブック』の全体像と核心

DS-930（デジタル社会推進実践ガイドブック）は、デジタル庁が公開している標準ガイドライン群の **Informative（参考）文書** です。法律や強制規範（Normative 文書）そのものではありませんが、上位規範である DS-920（生成AIの調達・利活用ガイドライン）や統一基準群を前提に、現場でそのまま使える設計・運用ルールへ落とし込んでいます。

構成は大きく第1部「考え方とルール」、第2部「実践のための参考例とチェックリスト」、第3部「付録」の3部構成です。96ページを通して一貫している設計思想は、**AIへのお願い（指示ファイル）と技術的な強制（権限・サンドボックス・フック）を明確に分けること**にあります。

![デジタル庁 DS-930 の統制モデル（お願いと強制の分離）](/images/digital-agency-ds930-claude-code-audit/ds930-defense-layers.png)

DS-930 の 2.1.1 節では、リポジトリに置く `AGENTS.md` や `CLAUDE.md` は「作業の開始時に AI へ渡す文脈（指示）であり、AI が必ず従うことを保証するものではない」と明記されています。破られて困る操作は、以下の3層を組み合わせて技術的に止める設計です。

1. **権限ルール**（`permissions`）: `Read`・`Edit`・`WebFetch`・`Bash` などのツール呼び出しごとに、拒否（`deny`）・確認（`ask`）・許可（`allow`）を定める層です。
2. **サンドボックス**（`sandbox`）: AI が実行するシェルコマンド（`Bash`）のファイル読み取り範囲とネットワーク通信先を、OS 側の仕組みで閉じ込める隔離層です。`Read` や `Edit` といったファイル操作ツール自体はサンドボックスの対象外なので、権限ルールと両方組む前提になっています。
3. **フック**（`hooks`）: ツール実行の直前・直後に独自スクリプトを走らせ、条件に反する操作を終了コード `2` で止める補助層です。

## 手元の Claude Code 環境を10項目で点検してみた

DS-930 には公式の「10項目一覧」があるわけではありませんが、2.1 節（AI エージェント設定ファイル）と 2.3.2 節（Claude Code の権限・サンドボックス設定例）から、設定ファイルだけで機械的に合否を判定できる10項目を筆者が選び、標準ライブラリだけで動く点検スクリプトを作りました。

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

普段使っている設定管理リポジトリ（`nix-config`）上で実際に実行した出力がこちらです。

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

さらに、`~/.claude/settings.json` の中身と関連設定を掘り下げて確認すると、スクリプトの数値以上に興味深い実態が見えました。

- **指示ファイルの行数**（合格）: ユーザー全体の `~/.claude/CLAUDE.md`（87行）、`~/.codex/AGENTS.md`（81行）、`~/.gemini/GEMINI.md`（88行）、リポジトリ直下の `AGENTS.md`（26行）はいずれも DS-930 の目安である **200行未満** に収まっていました。
- **2回失敗で停止ルール**（未記載）: DS-930 の 1.7.6 節（AI との作業の進め方の原則）および 2.1.3 節の `AGENTS.md` 例が推奨する「同じ修正方針で2回失敗したら3回目を試さず止まり、前提を見直す」ルールは、手元の `CLAUDE.md` には記載がありませんでした。
- **確認スキップの有効化**（要見直し）: `disableBypassPermissionsMode` が未設定であるだけでなく、`skipDangerousModePermissionPrompt: true` が入っていました。自律作業を止めない利便性寄りになっており、DS-930 の 2.3.1 節（確認・制限をすべて省略するモードは使用しない）とは真っ向から衝突します。
- **`PreToolUse` フックの中身**（部分適合）: 点検上は `PASS`（1件）になりましたが、入っていたのはツール連携用の汎用フック（`matcher: *`）であり、本番接続や破壊コマンドを止めるセキュリティ用ガードではありませんでした。件数だけでは安心できない好例です。
- **MCP サーバー**（最小構成）: `~/.claude.json` の `mcpServers` は **0件** でした。DS-930 の 2.3.3 節が求める「業務上必要なものだけに絞る」原則には合致しています。

## 個人開発で「採る項目」と「見送る項目」の仕分け

DS-930 は政府情報システム開発を想定しているため、96ページの全項目を個人開発や小規模チームへそのまま持ち込むと運用が破綻します。実際、DS-930 自身も冒頭で「プロジェクトの内容に応じて取捨選択して用いる」と明記しています。

10項目＋周辺ルールを **個人開発での実用性** と **チーム・業務開発での重要度** で仕分けると、次の表になります。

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

## 2/10 から引き上げるための最小ベースライン設定

「まずは個人プロジェクトや小規模チームのリポジトリで、実用性を壊さずに DS-930 のおいしいところを取り入れたい」という場合の最小ベースラインです。DS-930 の 2.3.2 節 ① の設定例をベースに、日常開発で詰まりにくい最小構成へ絞っています。

### 1. プロジェクト共有の `.claude/settings.json`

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
**`deny` と `sandbox.filesystem.denyRead` の両方に `~/.ssh` や `~/.aws` を書く理由**
Claude Code の `Read` や `Edit` といった組み込みツールは、シェル（`Bash`）を通さずにファイルを直接開くため、OS のサンドボックス設定（`sandbox.filesystem.denyRead`）の対象外になります。逆に、`Bash` 経由の `cat ~/.ssh/id_ed25519` は `Read(...)` ルールをすり抜けます。ツール側は `permissions.deny`、シェル側は `sandbox.filesystem.denyRead` の二段構えにするのが DS-930 の核心です。
:::

なお、DS-930 の 2.3.2 節では **「環境変数から認証情報を除く `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` は GitHub Actions 等の自動実行向けであり、手元の端末で使うと他の設定が効かなくなる場合があるため用いない」** と具体的に注意喚起されています。何でもオンにすれば安全というわけではない点も、公式設定例を読む価値があります。

### 2. `AGENTS.md`（正本）と `CLAUDE.md` のつなぎ方

DS-930 の 2.1.2 節・2.1.3 節では、複数のコーディングエージェント（Claude Code・Codex CLI・Gemini CLI）を併用する場合、**`AGENTS.md` を Single Source of Truth（唯一の正本）** とし、同じ内容を別ファイルへコピーしない原則を示しています。

ただし、現行の Claude Code は既定で `AGENTS.md` を読み込む一方、リポジトリに `CLAUDE.md` や `CLAUDE.local.md` が併存すると `AGENTS.md` を読み込まない仕様です（DS-930 の表26にも同旨の記載があります）。`CLAUDE.md` と併用する場合は、次のように1行だけ書いて参照させるのが安全です。

```markdown:CLAUDE.md
@AGENTS.md
```

そして正本の `AGENTS.md` には、DS-930 の 1.7.6 節（停止ルール）と 2.1.3 節のテンプレート（確定テストの保護）から、特に効果が高い次の3ルールを短く入れておきます（全体で200行未満を厳守）。

```markdown:AGENTS.md（追記例）
## 停止ルールとテスト保護
- 同じ修正方針で2回失敗した場合は、3回目を同じ方針で試さず作業を止め、前提を見直して人間に確認する。
- 確定済みのテストケースや期待値をAIの判断で書き換えない。実装を動かした出力をそのままテストの期待値にしない。
- 判断に迷う仕様・破壊的操作・認証情報の扱いは推測で進めず確認を求める。
```

## DS-930 の設定例でも残る 3 つの落とし穴

DS-930 は非常に実務的ですが、設定例をそのままコピペしただけで「完全に安全」と思い込むと踏む落とし穴もあります。ここでは、過去の検証記事で実測した内容と照らし合わせて3点整理します。

### 1. `sandbox` を有効化しただけでは、デフォルトで鍵が読める

Claude Code の `/sandbox` を有効化すると「もうホームディレクトリの鍵は守られている」と錯覚しがちですが、初期設定のままでは読み取り制限が緩く、`~/.ssh` や `~/.aws` などを明示的に `denyRead` へ列挙しないとシェルから読めてしまいます。また `allowUnsandboxedCommands: false` を付けないと、サンドボックス内で失敗したコマンドを外部で再実行できてしまいます。

https://zenn.dev/nalt/articles/claude-code-sandbox-srt-pitfalls

### 2. `permissions.deny` の `Bash(...)` 文字列一致は書き方の違いで抜ける

DS-930 の 2.3.2 節 ④ では「コマンドの引数を絞り込むルール（特定の URL だけを許可する等）は、書き方の違いで回避されやすい」と明記されています。

実際に筆者が別検証（Claude Code v2.1.345）で `permissions.deny` の挙動を確かめた範囲でも、フルパス呼び出し（`/usr/bin/...`）や `env`・`cd &&` 経由は本体の `deny` が止めた一方、`rm -fr`・`rm -r -f`・`git -C`・`sh -c`・`eval` のようにフラグの並びやサブシェル表現を変えたケースは `Bash(...)` のパターン一致を素通りしました（この21パターンの詳細と `PreToolUse` フック実装は別記事で検証しています）。

DS-930 の 2.3.2 節 ③ に載っている本番遮断フック（`block-production.sh`）も、`grep -Eqi 'prod\.|production|--context[= ]?prod'` という文字列検査であり、DS-930 自身が **「フックは補助的な対策であり、主な対策は本番環境の認証情報をエージェントから参照できないようにすること」** と念押ししています。知能（モデル）と権限（認証情報の置き場）を物理的に分ける設計が本丸です。

https://zenn.dev/nalt/articles/agentic-harness-security-architecture

### 3. MCP サーバーは「導入時の確認」だけでは守れない

DS-930 の 2.3.3 節（MCP 等の外部連携で確認すべき観点）では、MCP（Model Context Protocol）について米国国家安全保障局（NSA）の 2026年5月ガイドラインを参照しつつ、12個の確認観点を挙げています。なかでも2番目の「承認後の変更（バージョン固定とツール定義の変化監視）」は、一度承認した MCP サーバーが後から依存パッケージやツール説明文をすり替える攻撃（Rug Pull / 依存ドリフト）を明確に意識した項目です。

MCP を導入するときは、起動コマンドのバージョン固定とツール定義のハッシュ監視を組み合わせる必要があります。

https://zenn.dev/nalt/articles/mcp-uvx-dependency-drift-security

https://zenn.dev/nalt/articles/mcp-tool-poisoning-pinning-proxy

## 実際に手元の環境を直して再採点してみた（2/10 → 6/10）

「2/10 だった」で終わらせず、日常開発や自律ボット運用を壊さない範囲で、実際に手元の `~/.claude/settings.json` へ 4 項目を反映して再採点しました。

- **反映した 4 項目**:
  1. `permissions.deny`（7件: `.env` / `.env.*` / `secrets/**` / `~/.ssh/**` / `~/.aws/**` の Read 拒否と `git push --force` / `-f` 拒否）
  2. `sandbox.enabled: true`
  3. `sandbox.filesystem.denyRead`（6件: `~/.ssh`・`~/.aws`・`~/.config/gcloud`・`~/.azure`・`~/.kube/config`・`~/.gnupg`）
  4. `cleanupPeriodDays: 90`
- **グローバル設定であえて見送った 4 項目と理由**:
  - `disableBypassPermissionsMode: "disable"`（#2）: 自律ボット・ワーカー運用と衝突する恐れがあるため見送り
  - `allowUnsandboxedCommands: false`（#5）・`failIfUnavailable: true`（#6）: ローカル CLI やデーモン連携で詰まったときの逃げ道を残すため、本番リポジトリ単位で厳格化する方針
  - `sandbox.network.allowedDomains`（#8）: グローバルで通信先を絞ると日常の調査や一次ソース確認まで止まるため、プロジェクト単位の `.claude/settings.json` で絞る前提

反映後、同じ `nix-config` ディレクトリで `audit_ds930.py` を再実行した結果がこちらです。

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

反映後に `claude -p` で通常コマンド（`git status --short`）を実行したところ、設定エラーなく動作し、サンドボックスによる SSH 認証情報の保護が有効になっていることも確認できました。個人端末のグローバル設定としては「10/10 の満点」を目指すより、**副作用なく効く 6/10 までを全体へ入れ、残り 4 項目はプロジェクト単位で締める** のが現実的な落とし所でした。

## 保存用：DS-930 導入・見直しチェックリスト（10項目）

自分のリポジトリへ設定を入れるとき・四半期ごとに棚卸しするときにそのまま使えるチェックリストです。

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

## まとめ

デジタル庁 DS-930『AI駆動開発実践ガイドブック』は、96ページの政府向け文書という見た目とは裏腹に、2.1 節と 2.3.2 節だけで見れば **Claude Code / Codex CLI ユーザーの現実的な設定ベースライン** としてそのまま使える密度があります。

手元の環境を10項目で点検して「2/10 しか適合していなかった」ことで、指示ファイルの行数だけは守れていた一方で、サンドボックスや `permissions.deny` の技術的な強制層が丸ごと抜けていた実態がはっきりしました。副作用の少ない 4 項目だけでもグローバルへ反映すると **2/10 → 6/10** まで底上げできます。まずは記事内の `audit_ds930.py` を手元で走らせ、`.env` と鍵の二段拒否（`permissions.deny` + `sandbox.filesystem.denyRead`）から埋めてみてください。

## 参考資料

- デジタル庁 プレスリリース（2026年12月17日）「AIを活用した政府情報システム開発の実践的な指針『AI駆動開発実践ガイドブック』を公表します」

https://www.digital.go.jp/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79

- デジタル庁 DS-930『AI駆動開発実践ガイドブック ― AI を活用した政府情報システム開発の実践的な指針 ―』（2026年12月17日 1.0版 PDF）

https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf

- Claude Code 公式ドキュメント（Best Practices）

https://code.claude.com/docs/en/best-practices
