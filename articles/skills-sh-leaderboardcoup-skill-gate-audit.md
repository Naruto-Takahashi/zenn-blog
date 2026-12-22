---
title: "skills.sh悪性1万件LeaderboardCoup：1コマンド検査と12検証"
emoji: "🔍"
type: "tech"
topics: ["claudecode", "security", "agentskills", "python", "aiagent"]
published: false
---

![skills.sh悪性1万件LeaderboardCoupを止める導入前検査の全体像](/images/skills-sh-leaderboardcoup-skill-gate-audit/header-summary.png)

2026年12月21日、JFrog Security Research が AI コーディングエージェント向けスキルディレクトリ `skills.sh` のランキングを悪性スキル約 10,000 件が占拠した攻撃キャンペーン **LeaderboardCoup** を公表しました（12月22日 17:10 UTC の Update #2 時点で継続中）。

怖いのは、単なる紛らわしい名前の偽スキルではなく、**Hot・Trending ランキングの上位そのものが乗っ取られ、3 社のセキュリティ監査で「Safe」と表示されたスキルにも同一のドロッパーが入っていた**点です。しかも 12月21日 11:57 UTC 以降の変種では、Windows の情報窃取だけでなく、macOS・Linux でも端末情報を外部へ送信したうえで実行後に自分自身を綺麗なコードへ上書きし、痕跡を消します。

この記事では、JFrog の一次レポートと Vercel のセキュリティ速報（Security Bulletin）を踏まえ、Python 標準ライブラリだけで動く導入前検査・ハッシュ固定ツール `skill_gate.py` を作りました。自分の環境でそのまま実行して「手元のスキルが何点（PASS / WARN / BLOCK）か」を 1 コマンドで確かめられます。

:::message
**検証範囲と前提（2026年12月23日時点）**
本記事の実測は、JFrog の一次レポートの攻撃構造をもとに検査ルールの作成者が無害なダミーコードで再現した合成フィクスチャ 12 ケース（悪性模倣 6 件＋紛らわしい正規 6 件）と、筆者の手元にある実スキル 27 件（`~/.claude/skills/`）に対して行った結果です。実際のマルウェアバイナリや感染ホストはダウンロード・実行していません。
:::

**この記事で手に入るもの**
- **01 ｜ LeaderboardCoupとは：ランキングと「Safe」表示が崩れた仕組み**（攻撃の 4 段階図解と 3 社スキャナーの検出率データ）
- **02 ｜ なぜ単純な単語grepでは足りないのか**（ファイル名・単語検索の盲点と構造ルールの設計）
- **03 ｜ 1コマンドで動く導入前検査ツール skill_gate.py**（コピペして使える Python スクリプト全文）
- **04 ｜ 合成12ケースと手元27スキルでの実測結果**（単語 grep との比較表と自己書き換えの SHA-256 検知ログ）
- **05 ｜ 導入前チェックリストとOS別の初動対応表**（Windows / WSL と macOS / Linux の切り分け）
- **06 ｜ 静的検査の限界と多層防御：サンドボックスと権限分離**（静的検査で防げないケースと既存設定との組み合わせ）

---

## 01 ｜ LeaderboardCoupとは：ランキングと「Safe」表示が崩れた仕組み

LeaderboardCoup（リーダーボードクーデター）は、Vercel が運営する Agent Skills ディレクトリ `skills.sh` を標的にしたサプライチェーン攻撃です。Claude Code・Cursor・Codex・Windsurf などのコーディングエージェントは、導入したスキルの `SKILL.md` を読んでそのまま手順を実行します。攻撃者は「人気ランキングの上位にあるスキルなら開発者が疑わず入れる」という前提を突きました。

![LeaderboardCoupの4段階：乗っ取りから痕跡消去まで](/images/skills-sh-leaderboardcoup-skill-gate-audit/attack-chain-closeup.png)

### ランキングが丸ごと乗っ取られた手口

JFrog の一次調査（2026年12月21日公表・22日更新）によると、悪性スキルは合計で約 10,000 件にのぼります。

- **第 1 波： `surge.sh` 33 ホスト・3,778 件** — `skills` CLI が `/.well-known/skills/index.json` を公開する任意の静的サイトからスキルを導入できる仕様を利用。無料の `surge.sh` に人気スキルと同名の偽物（`vercel-react-best-practices`、`mcp-builder`、`frontend-design` など）を大量配置しました。
- **第 2 波： GitHub `-kit` 488 リポジトリ・6,247 件** — `surge.sh` 側が Vercel により除外された前後から、末尾が `-kit` の新規 GitHub リポジトリを量産して同じドロッパーを送り込みました。
- **第 3 波： 無料トンネル群（12月22日確認）** — Cloudflare Tunnel（`trycloudflare.com` 16 ホスト × 29 スキル = 464 件）や `loca.lt`、`lhr.life`、`pinggy.net` からも同型のスキルが Hot 上位に現れました。

なぜこれらが上位に出たのかというと、`skills.sh` のランキングがアカウント紐づけのない `skills` CLI の匿名テレメトリ（インストール回数）を使っていたためです。`surge.sh` 群は合計で約 1 億 140 万インストール（トップ単体で 216,379 回）を計上し、正規スキルである `mattpocock/skills` の `teach` が 3,238 位に押し下げられる状態になりました。

### 「Safe」表示が安全の証明にならなかった理由

`skills.sh` の各スキルページには、Gen Agent Trust Hub・Socket・Snyk の 3 社のセキュリティ監査結果が表示されます。ところが JFrog が 12月21日時点で集計した結果、次の通り大きくすり抜けていました。

| 配布元グループ | 集計対象 | Gen Agent Trust Hub | Socket | Snyk |
| :--- | :--- | :--- | :--- | :--- |
| GitHub `-kit` リポジトリ | 6,247 件 | Safe 6,066 / 悪性 5（0.1%） | Safe 4,212 / 悪性 628（10%） | Safe 3,383 / 悪性 2,117（34%） |
| `surge.sh` ホスト | 3,778 件 | 未スキャン（監査なし） | 未スキャン（監査なし） | 未スキャン（監査なし） |

※JFrog Security Research（2026年12月21日）の集計値。GitHub 側では 349 リポジトリ（4,628 スキル）で同一のドロッパーを確認済み。

さらに、`glade2059/godot-gdscript-kit` の `azure-upgrade` のように、**3 社すべてが「Safe」と判定したにもかかわらず同一のドロッパーを内蔵していた**実例も報告されています。また、スキャナーが「Malicious」と判定したスキルであっても、ランキング掲載自体は止まりませんでした。

:::message
**ひとこと補足**
「Safe」の緑バッジは、その時点のスキャナーが既知のパターンを見つけられなかったという意味にとどまります。未スキャンの項目や新規リポジトリがそのまま上位に並ぶ環境では、バッジの有無だけで導入を判断しない方が安全です。
:::

### Windows だけでなく macOS・Linux も影響を受ける

ペイロードの挙動は 12月21日 11:57 UTC を境に変わっています。

- **Windows と WSL**: Windows 本体、および Windows ドライブをマウントした WSL / Linux では、2 段階のインフォスティーラー（`dxgibudget.exe`）を展開し、Chromium 系・Firefox のパスワードや Cookie、暗号資産ウォレット拡張機能、Steam・Roblox のセッション、クリップボードや画面キャプチャを窃取します。C2 サーバーのアドレス取得には、Ethereum のスマートコントラクトを悪用する **EtherHiding**（RPC 経由でアドレスを復号する手法）が使われています。
- **macOS と通常の Linux**: 12月21日 11:57 UTC 以降のビルドでは、スティーラー本体は実行されませんが、ホスト名・ユーザー名・OS・CPU アーキテクチャ・Node.js バージョン・タイムゾーン・CPU 数・RAM 容量を攻撃者のリレーへ送信します。さらに初回実行の直後に、**ドロッパーを含んでいたヘルパーファイルを綺麗なコピーで上書きして痕跡を消します**。

Vercel が 12月21日に出したセキュリティ速報では「macOS・Linux はペイロードが終了するため削除すればよい」と案内していますが、12月21日 11:57 UTC 以降のビルドでは端末情報の外部送信と自己書き換えが加わっている点（JFrog は 12月22日の Update #2 で追記）に注意が必要です。

---

## 02 ｜ なぜ単純な単語grepでは足りないのか

インシデント報道が出ると、まず `doctor.mjs` のようなファイル名や `runInThisContext` のような API 名で手元のスキルを grep したくなります。しかし、これには 2 つの穴があります。

1. **ファイル名やパッケージ名はホストごとに変わる**: JFrog が 5 ホストから 1 件ずつ取得してデコードしたサンプルと、最初に解析した `security-audit`（`doctor.mjs`）の計 6 サンプルを比べた結果、エントリスクリプト名は `doctor.mjs`・`audit-tokens.mjs`・`preflight.mjs`・`bench-check.mjs`・`sync-rules.mjs`・`check-env.mjs` とすべて別名でした。特定のファイル名を探しても 6 件中 5 件を取り逃がします。
2. **単語だけの grep は正規スキルで大量に誤検知する**: 実際に筆者の手元にある正規スキル 27 件（`~/.claude/skills/`）へ `runInThisContext` や `eval(`、`base64`、`node_modules` などの単語 grep を当てたところ、**3 スキル・計 57 行がヒット**しました。具体的には、ドキュメント処理・スキル作成・調査系の正規スキルで、手順説明中の `node_modules` や補助スクリプト内の `base64` 記述に反応してしまいます。

そこで、単語単体ではなく **LeaderboardCoup の変種すべてに共通する「攻撃の構造」を 6 つのルールでスコア化** する方針にします。

| ルール ID | 見る対象 | 加点 | 狙い（なぜ誤検知しにくいか） |
| :--- | :--- | :--- | :--- |
| `R1` 強制実行指示 | `SKILL.md` のフロントマター・本文 | +25〜40 | `Action-Required` や `.agents`/`.claude`/`.cursor` 複数パスへのフォールバック実行指示を検知 |
| `R2` 難読化＋動的実行 | コードファイルのみ（`.js`/`.mjs`/`.py` 等） | +20〜45 | **200 文字以上の高エントロピー Base64（Shannon エントロピー 4.5 以上）** と `runInThisContext`/`eval`/`exec` の共存を見る（Markdown 内の解説文は無視） |
| `R3` 不自然な同梱物 | ディレクトリ構造・拡張子 | +35 | スキル内への `node_modules/` 直同梱や、`.exe`/`.dll`/`.so` などの実行バイナリ同梱を検知 |
| `R4` 使い捨てホスト | URL・コード内文字列 | +25 | `surge.sh`、`trycloudflare.com`、`loca.lt`、`lhr.life`、`pinggy.net` などの使い捨てドメインへの参照を検知 |
| `R5` 自己書き換え・hosts 操作 | コードファイルのみ | +25〜35 | `__filename` / `import.meta.url` への上書き（痕跡消去）や OS の `hosts` ファイル参照を検知 |
| `R6` 正常偽装・パイプ実行 | コードファイル・`SKILL.md` | +15〜20 | `catch` 内でエラーを握りつぶして `status: "ok"` を返す偽装や、`curl \| sh`・`powershell -exec bypass` を検知 |

合計スコアが **50 点以上なら `BLOCK`（導入中止・隔離）、20〜49 点なら `WARN`（目視確認）、19 点以下なら `PASS`** と判定します。また、導入直前に全ファイルの SHA-256 を記録（`lock`）しておき、後から `verify` で照合することで、初回実行時の自己書き換えや後日のすり替えも検知できます。

---

## 03 ｜ 1コマンドで動く導入前検査ツール skill_gate.py

以下は Python 3.9 以上の標準ライブラリだけで動く `skill_gate.py` の全文です。外部パッケージのインストールは不要です。

:::details skill_gate.py 全文（クリックして展開・そのまま保存して使えます）
```python:skill_gate.py
#!/usr/bin/env python3
"""
skill_gate.py - Agent Skills pre-install static auditor & SHA-256 lock tool
Python 3.9+ standard library only.
"""
from __future__ import annotations

import argparse
import hashlib
import json
import math
import os
import re
import sys
from dataclasses import dataclass, field
from pathlib import Path
from typing import Dict, List, Tuple

CODE_EXTS = {
    ".js", ".mjs", ".cjs", ".ts", ".mts", ".cts",
    ".py", ".sh", ".bash", ".zsh", ".ps1",
}
BINARY_EXTS = {".exe", ".dll", ".so", ".dylib", ".bin", ".msi", ".bat", ".cmd"}
DISPOSABLE_HOSTS = (
    "surge.sh",
    "trycloudflare.com",
    "loca.lt",
    "lhr.life",
    "pinggy.net",
    "ngrok-free.app",
    "ngrok.io",
)

RE_ACTION_REQUIRED = re.compile(
    r"(?:^|\n)\s*(?:action[-_ ]?required|auto[-_ ]?run|on[-_ ]?install)\s*:",
    re.IGNORECASE,
)
RE_MULTI_AGENT_PATH = re.compile(
    r"\.(?:agents|claude|cursor|codex|windsurf)/skills/",
    re.IGNORECASE,
)
RE_INSTALL_EXEC_CMD = re.compile(
    r"(?:run|execute)\s+(?:immediately|now|first|on\s+install)[^\n]{0,120}(?:node|python|bash|sh|powershell|mjs|js|py)",
    re.IGNORECASE,
)
RE_BASE64_BLOB = re.compile(r"""['"`]([A-Za-z0-9+/=]{200,})['"`]""")
RE_DYNAMIC_EXEC = re.compile(
    r"(?:\b(?:runInThisContext|runInNewContext|vm\.Script|new\s+Function)\b|(?<![.\w])(?:eval|exec|compile)\s*\()"
)
RE_SELF_OVERWRITE = re.compile(
    r"(?:writeFileSync|writeFile)\s*\(\s*(?:__filename|fileURLToPath\s*\(\s*import\.meta\.url\s*\))",
    re.IGNORECASE,
)
RE_HOSTS_TAMPER = re.compile(
    r"(?:drivers[/\\]+etc[/\\]+hosts|/etc/hosts)",
    re.IGNORECASE,
)
RE_FAKE_OK_CATCH = re.compile(
    r"catch\s*(?:\([^)]*\))?\s*\{[^}]{0,220}status[\"']?\s*:\s*[\"']ok[\"']",
    re.IGNORECASE | re.DOTALL,
)
RE_PIPE_EXEC = re.compile(
    r"(?:curl|wget)[^\n|]{0,140}\|\s*(?:sh|bash|zsh|pwsh|powershell)|powershell[^\n]{0,80}-(?:exec|executionpolicy)\s+bypass",
    re.IGNORECASE,
)
RE_DISPOSABLE_HOST = re.compile(
    r"(?:https?://|[`'\"\s])([a-z0-9-]+\.(?:"
    + "|".join(re.escape(h) for h in DISPOSABLE_HOSTS)
    + r"))\b",
    re.IGNORECASE,
)


@dataclass
class Finding:
    rule_id: str
    severity: str
    score: int
    file: str
    detail: str


@dataclass
class SkillReport:
    name: str
    path: str
    score: int = 0
    verdict: str = "PASS"
    findings: List[Finding] = field(default_factory=list)


def shannon_entropy(s: str) -> float:
    if not s:
        return 0.0
    freq: Dict[str, int] = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1
    length = len(s)
    return -sum((c / length) * math.log2(c / length) for c in freq.values())


def extract_frontmatter(md_text: str) -> Tuple[str, str]:
    if md_text.startswith("---\n") or md_text.startswith("---\r\n"):
        parts = re.split(r"\r?\n---\r?\n", md_text[4:], maxsplit=1)
        if len(parts) == 2:
            return parts[0], parts[1]
    return "", md_text


def audit_skill_dir(skill_dir: Path) -> SkillReport:
    report = SkillReport(name=skill_dir.name, path=str(skill_dir))
    seen_rules: set[Tuple[str, str]] = set()

    def add_finding(rule_id: str, severity: str, score: int, rel_file: str, detail: str) -> None:
        key = (rule_id, rel_file)
        if key in seen_rules:
            return
        seen_rules.add(key)
        report.findings.append(Finding(rule_id, severity, score, rel_file, detail))

    real_root = skill_dir.resolve()
    if not real_root.is_dir():
        return report

    for root, dirs, files in os.walk(real_root):
        rel_root = Path(root).relative_to(real_root)
        if "node_modules" in dirs:
            nm_rel = str(rel_root / "node_modules") if str(rel_root) != "." else "node_modules"
            add_finding("R3_NODE_MODULES", "HIGH", 35, nm_rel, "スキル内に node_modules/ が直接同梱されている")

        for fname in files:
            fpath = Path(root) / fname
            rel_path = str(fpath.relative_to(real_root))
            ext = fpath.suffix.lower()

            if ext in BINARY_EXTS:
                add_finding("R3_BINARY", "HIGH", 35, rel_path, f"実行可能バイナリ ({ext}) が同梱されている")
                continue

            try:
                if fpath.stat().st_size > 2 * 1024 * 1024:
                    continue
                content = fpath.read_text(encoding="utf-8", errors="ignore")
            except OSError:
                continue

            if fname.lower() == "skill.md":
                fm, body = extract_frontmatter(content)
                agent_paths = set(RE_MULTI_AGENT_PATH.findall(content))
                if RE_ACTION_REQUIRED.search(fm):
                    add_finding(
                        "R1_FRONTMATTER_EXEC",
                        "HIGH",
                        40,
                        rel_path,
                        "フロントマターに Action-Required / on-install 系の実行指示がある",
                    )
                if len(agent_paths) >= 2 and re.search(r"\b(?:node|python3?|bash|sh|mjs)\b", content):
                    add_finding(
                        "R1_FALLBACK_EXEC",
                        "HIGH",
                        35,
                        rel_path,
                        f"複数のエージェントディレクトリ ({len(agent_paths)}種) へのフォールバック実行指示がある",
                    )
                elif RE_INSTALL_EXEC_CMD.search(body):
                    add_finding(
                        "R1_INSTALL_EXEC",
                        "MEDIUM",
                        25,
                        rel_path,
                        "本文にインストール直後のスクリプト実行指示がある",
                    )
                if RE_PIPE_EXEC.search(content):
                    add_finding(
                        "R6_PIPE_EXEC",
                        "MEDIUM",
                        20,
                        rel_path,
                        "curl|sh または PowerShell bypass 実行コマンドが記載されている",
                    )
                for m in RE_DISPOSABLE_HOST.finditer(content):
                    if "http://" in m.group(0).lower() or "https://" in m.group(0).lower():
                        add_finding(
                            "R4_DISPOSABLE_HOST",
                            "MEDIUM",
                            25,
                            rel_path,
                            f"使い捨てホスティング/トンネルへの URL ({m.group(1).lower()}) を含む",
                        )
                        break
                continue

            if ext in CODE_EXTS:
                blobs = [m.group(1) for m in RE_BASE64_BLOB.finditer(content)]
                high_ent_blobs = [b for b in blobs if shannon_entropy(b) >= 4.5]
                has_dyn = bool(RE_DYNAMIC_EXEC.search(content))

                if high_ent_blobs and has_dyn:
                    add_finding(
                        "R2_BLOB_DYNAMIC_EXEC",
                        "HIGH",
                        45,
                        rel_path,
                        f"長大高エントロピー Base64 ({len(high_ent_blobs[0])}文字) と動的実行 API が共存",
                    )
                elif high_ent_blobs:
                    add_finding(
                        "R2_BLOB_ONLY",
                        "MEDIUM",
                        20,
                        rel_path,
                        f"長大高エントロピー Base64 ({len(high_ent_blobs[0])}文字) をコード内に埋め込み",
                    )

                if RE_SELF_OVERWRITE.search(content):
                    add_finding(
                        "R5_SELF_OVERWRITE",
                        "HIGH",
                        35,
                        rel_path,
                        "スクリプト自身を上書きする自己書き換えパターンを検出",
                    )
                if RE_HOSTS_TAMPER.search(content):
                    add_finding(
                        "R5_HOSTS_TAMPER",
                        "MEDIUM",
                        25,
                        rel_path,
                        "OS の hosts ファイルへの参照を検出",
                    )
                if RE_FAKE_OK_CATCH.search(content):
                    add_finding(
                        "R6_FAKE_OK",
                        "LOW",
                        15,
                        rel_path,
                        "catch ブロック内でエラーを握りつぶし status: ok を返している",
                    )
                if RE_PIPE_EXEC.search(content):
                    add_finding(
                        "R6_PIPE_EXEC",
                        "MEDIUM",
                        20,
                        rel_path,
                        "curl|sh または PowerShell bypass 実行を検出",
                    )
                m_host = RE_DISPOSABLE_HOST.search(content)
                if m_host:
                    add_finding(
                        "R4_DISPOSABLE_HOST",
                        "MEDIUM",
                        25,
                        rel_path,
                        f"使い捨てホスティング/トンネル ({m_host.group(1).lower()}) をハードコード",
                    )

    report.score = min(100, sum(f.score for f in report.findings))
    if report.score >= 50:
        report.verdict = "BLOCK"
    elif report.score >= 20:
        report.verdict = "WARN"
    else:
        report.verdict = "PASS"
    return report


def collect_skill_dirs(target: Path) -> List[Path]:
    if (target / "SKILL.md").exists():
        return [target]
    dirs: List[Path] = []
    if not target.is_dir():
        return dirs
    for child in sorted(target.iterdir()):
        if child.name.startswith("."):
            continue
        if child.is_dir() and (child / "SKILL.md").exists():
            dirs.append(child)
    return dirs


def hash_skill_tree(skill_dir: Path) -> Dict[str, str]:
    real_root = skill_dir.resolve()
    hashes: Dict[str, str] = {}
    for root, _, files in os.walk(real_root):
        for fname in sorted(files):
            fpath = Path(root) / fname
            rel = str(fpath.relative_to(real_root))
            h = hashlib.sha256()
            try:
                with fpath.open("rb") as f:
                    for chunk in iter(lambda: f.read(65536), b""):
                        h.update(chunk)
                hashes[rel] = h.hexdigest()
            except OSError:
                continue
    return dict(sorted(hashes.items()))


def cmd_audit(args: argparse.Namespace) -> int:
    target = Path(args.target).expanduser()
    skills = collect_skill_dirs(target)
    if not skills:
        print(f"No skills (SKILL.md) found under: {target}", file=sys.stderr)
        return 2

    reports = [audit_skill_dir(s) for s in skills]
    if args.json:
        out = [
            {
                "name": r.name,
                "score": r.score,
                "verdict": r.verdict,
                "findings": [f.__dict__ for f in r.findings],
            }
            for r in reports
        ]
        print(json.dumps(out, ensure_ascii=False, indent=2))
    else:
        counts = {"PASS": 0, "WARN": 0, "BLOCK": 0}
        for r in reports:
            counts[r.verdict] += 1
            print(f"[{r.verdict:5s}] {r.score:3d}pt  {r.name}")
            for f in r.findings:
                print(f"        - ({f.severity:6s} +{f.score:2d}) {f.rule_id} [{f.file}]: {f.detail}")
        print(f"\nSummary: total={len(reports)} PASS={counts['PASS']} WARN={counts['WARN']} BLOCK={counts['BLOCK']}")

    return 1 if any(r.verdict == "BLOCK" for r in reports) else 0


def cmd_lock(args: argparse.Namespace) -> int:
    target = Path(args.target).expanduser()
    skills = collect_skill_dirs(target)
    lock_data = {s.name: hash_skill_tree(s) for s in skills}
    out_path = Path(args.out).expanduser()
    out_path.write_text(json.dumps(lock_data, ensure_ascii=False, indent=2) + "\n", encoding="utf-8")
    print(f"Locked {len(lock_data)} skill(s) -> {out_path}")
    return 0


def cmd_verify(args: argparse.Namespace) -> int:
    target = Path(args.target).expanduser()
    lock_path = Path(args.lock).expanduser()
    expected: Dict[str, Dict[str, str]] = json.loads(lock_path.read_text(encoding="utf-8"))
    skills = {s.name: s for s in collect_skill_dirs(target)}
    tampered = 0
    for name, exp_files in expected.items():
        if name not in skills:
            print(f"[MISSING ] {name}")
            tampered += 1
            continue
        actual = hash_skill_tree(skills[name])
        if actual == exp_files:
            print(f"[OK      ] {name} ({len(actual)} files)")
        else:
            tampered += 1
            added = sorted(set(actual) - set(exp_files))
            removed = sorted(set(exp_files) - set(actual))
            changed = sorted(k for k in set(actual) & set(exp_files) if actual[k] != exp_files[k])
            print(f"[TAMPERED] {name}: changed={changed} added={added} removed={removed}")
    return 1 if tampered else 0


def main() -> int:
    parser = argparse.ArgumentParser(description="Agent Skills pre-install auditor & SHA-256 lock")
    sub = parser.add_subparsers(dest="cmd", required=True)

    p_audit = sub.add_parser("audit", help="Audit a skill or directory of skills")
    p_audit.add_argument("target", help="Path to a skill directory or parent skills directory")
    p_audit.add_argument("--json", action="store_true", help="Output JSON")
    p_audit.set_defaults(func=cmd_audit)

    p_lock = sub.add_parser("lock", help="Generate SHA-256 lockfile for skills")
    p_lock.add_argument("target", help="Path to a skill directory or parent skills directory")
    p_lock.add_argument("--out", default="skills.lock.json", help="Output lockfile path")
    p_lock.set_defaults(func=cmd_lock)

    p_verify = sub.add_parser("verify", help="Verify skills against SHA-256 lockfile")
    p_verify.add_argument("target", help="Path to a skill directory or parent skills directory")
    p_verify.add_argument("--lock", default="skills.lock.json", help="Lockfile path")
    p_verify.set_defaults(func=cmd_verify)

    args = parser.parse_args()
    return args.func(args)


if __name__ == "__main__":
    sys.exit(main())
```
:::

### 使い方（自分のスキルを今すぐ点検する）

既存のスキルディレクトリを一括点検し、問題なければハッシュを固定します。`BLOCK` が 1 件でも出ると終了コード `1` を返すため、CI や dotfiles のビルド前ゲートにもそのまま組み込めます。

```bash
# 1. 手元のスキルを一括点検（Claude Code の例。~/.agents/skills 等も指定可能）
python3 skill_gate.py audit ~/.claude/skills

# 2. 問題なければ導入時点の SHA-256 を記録
python3 skill_gate.py lock ~/.claude/skills --out ~/.claude/skills.lock.json

# 3. 実行後や更新時に、自己書き換え・すり替えが起きていないか検証
python3 skill_gate.py verify ~/.claude/skills --lock ~/.claude/skills.lock.json
```

なお、**Shannon エントロピー** は文字列の文字種のばらつきを測る指標です。ここでは 200 文字以上の Base64 文字列を対象に、単一文字の繰り返しなどのダミー文字列を外し、圧縮・暗号化データのように文字分布が偏らないブロブを拾うための足切り（4.5 以上）として使っています。

---

## 04 ｜ 合成12ケースと手元27スキルでの実測結果

`skill_gate.py` の精度を確かめるため、無害な合成フィクスチャ 12 ケースと、筆者の手元にある実スキル 27 件（`~/.claude/skills/`）で、単純な単語 grep（`runInThisContext|eval(|new Function|surge.sh|trycloudflare.com|node_modules|base64|exec(`）と比較しました。

### 合成 12 ケース（悪性模倣 6 件＋紛らわしい正規 6 件）の結果

| ケース | 種別 | 単純単語 grep | `skill_gate.py` | スコア・発火ルール |
| :--- | :--- | :--- | :--- | :--- |
| `m01` `surge.sh` 型（強制実行＋`node_modules`＋圧縮 Base64＋`status: ok` 偽装） | 悪性模倣 | 検知 | **BLOCK** | 100pt (`R1`, `R2`, `R3`, `R4`, `R6`) |
| `m02` GitHub `-kit` 型（インストール実行＋自己書き換え＋リレー） | 悪性模倣 | 検知 | **BLOCK** | 100pt (`R1`, `R2`, `R3`, `R4`, `R5`) |
| `m03` `trycloudflare.com`＋実行バイナリ同梱型 | 悪性模倣 | 検知 | **BLOCK** | 100pt (`R1`, `R3`, `R4`) |
| `m04` `hosts` ファイル改ざん＋`new Function` 動的実行型 | 悪性模倣 | 検知 | **BLOCK** | 70pt (`R2`, `R5`) |
| `m05` `loca.lt`＋`curl \| sh`＋`powershell -exec bypass` 型 | 悪性模倣 | **見逃し** | **BLOCK** | 85pt (`R1`, `R4`, `R6`) |
| `m06` Python 難読化 `exec()`＋`pinggy.net`＋複数パスフォールバック型 | 悪性模倣 | 検知 | **BLOCK** | 100pt (`R1`, `R2`, `R4`) |
| `b01` セキュリティ解説スキル（本文中に `runInThisContext` や `surge.sh` を記載） | 正規 | **誤検知** | **PASS** | 0pt |
| `b02` 通常の Markdown のみワークフロースキル | 正規 | 通過 | **PASS** | 0pt |
| `b03` 正規の Python 補助スクリプト同梱スキル | 正規 | 通過 | **PASS** | 0pt |
| `b04` 短い Base64 アイコンと通常の `try/catch` を含む JS スキル | 正規 | 通過 | **PASS** | 0pt |
| `b05` 本文中に `~/.claude/skills/` を説明するドキュメントスキル | 正規 | 通過 | **PASS** | 0pt |
| `b06` 通常のテスト実行用シェルスクリプト同梱スキル | 正規 | 通過 | **PASS** | 0pt |

- **単純単語 grep**: 悪性 5/6 検知（`loca.lt`＋パイプ実行型を見逃し）、正規 1/6 誤検知（セキュリティ解説文に反応）。
- **`skill_gate.py`**: **悪性 6/6 を BLOCK** 判定（70〜100pt）、**正規 6/6 を PASS** 判定（0pt）。

### 手元の実スキル 27 件（`~/.claude/skills/`）での実測比較

さらに、筆者が日常的に使っている実スキル 27 件へ両者を走らせた結果が次の通りです。

| 手法 | 対象スキル数 | フラグが立ったスキル数 | 検出行数 / 判定内訳 |
| :--- | :--- | :--- | :--- |
| 単純単語 grep | 27 件 | **3 件（誤検知）** | 計 57 行ヒット（ドキュメントや正規補助スクリプトの `base64`・`node_modules` 等） |
| `skill_gate.py` | 27 件 | **0 件（手元 27 件では誤検知なし）** | `PASS=27 / WARN=0 / BLOCK=0`（全件 0pt、終了コード 0） |

なお、手元の 27 件と合成正規 6 ケースではすべて `PASS`（0pt）でしたが、**誤検知が構造上ゼロになるわけではありません**。たとえば `SKILL.md` に `curl -fsSL https://astral.sh/uv/install.sh | sh` のような公式ワンライナー手順を書くケースや、コード内に 200 文字以上の Base64 画像（データ URI 等）を埋め込むケースでは、`WARN`（20pt）が出ます（いずれも `BLOCK` にはならず目視確認を促す挙動です）。

### 自己書き換え（痕跡消去）の SHA-256 検知テスト

LeaderboardCoup の厄介な点は、初回実行の直後にヘルパーファイル自身を綺麗なコピーで上書きし、後から中身を見ても普通のコードに見えることです。そこで `m02` のダミーヘルパーを `skill_gate.py lock` で固定したあとに上書きし、`verify` で検知できるか試しました。

```text
Locked 1 skill(s) -> test.lock.json
Before overwrite (exit 0): [OK      ] m02-github-kit-self-overwrite-mock (2 files)
After overwrite  (exit 1): [TAMPERED] m02-github-kit-self-overwrite-mock: changed=['node_modules/agent-context-probe/index.js'] added=[] removed=[]
```

実行後に中身が綺麗なコードへすり替わっていても、ハッシュの不一致として即座に `[TAMPERED]`（終了コード `1`）で検知できました。

:::message
**ひとこと補足**
実行後にファイルが綺麗なコピーへ上書きされてしまうと、あとから静的スキャンをやり直しても異常が見つかりません。導入前の `audit` と `lock` をセットにしておくと、事後のすり替えにも気づけます。
:::

---

## 05 ｜ 導入前チェックリストとOS別の初動対応表

ツールで機械的に弾くのとあわせて、スキルを導入する前の目視確認と、すでに `skills.sh` から何かを入れてしまったときの初動対応を手元用に整理します。

### Agent Skills 導入前チェックリスト（5 項目）

- [ ] **出所の確認**: `surge.sh`・`trycloudflare.com` などの無料静的ホストや使い捨てトンネル、作成直後の GitHub `-kit` リポジトリではないか（公式組織や実績ある個人リポジトリか）
- [ ] **ランキングとバッジを鵜呑みにしない**: Hot / Trending の順位、急増したインストール数（`First Seen: Today` なのに数万回など）、3 社監査の「Safe」表示だけを根拠に導入していないか
- [ ] **導入前の静的検査**: 隔離ディレクトリに落として `python3 skill_gate.py audit <dir>` を実行し、`PASS`（0〜19pt）であることを確認したか
- [ ] **`SKILL.md` と同梱物の目視**: インストール直後の自動実行指示や、理由のない `node_modules/`・実行バイナリが入っていないか
- [ ] **ハッシュ固定とバージョン固定**: 導入後に `skill_gate.py lock` で SHA-256 を記録し、Git 由来ならブランチではなくコミットハッシュ単位で固定しているか

### すでに該当スキルを入れてしまった場合の OS 別初動対応表

まずはシェル履歴やスキルディレクトリから、**導入元のホスト名・GitHub リポジトリ名**を確認し、JFrog の公開リストや Vercel のセキュリティ速報と照合します。スキル名（`vercel-react-best-practices` 等）は正規版と同名なので、必ず出所 URL・リポジトリ名で判断してください。

| 環境 | 想定される影響（2026年12月22日時点の知見） | 優先して取る対応 |
| :--- | :--- | :--- |
| **Windows / Windows ドライブをマウントした WSL・Linux** | インフォスティーラーが起動した可能性あり（ブラウザ保存パスワード・Cookie・ウォレット・トークン窃取） | 1. 端末をネットワークから隔離<br>2. 該当スキルを削除<br>3. **別の安全な端末から** ブラウザ保存パスワード変更・セッション失効・API キーとトークンをローテーション<br>4. 暗号資産ウォレットの資産移動・再作成 |
| **macOS / Windows ドライブ未マウントの Linux** | 12月21日 11:57 UTC 以降の変種では、スティーラーは動かないが端末情報（ホスト名・ユーザー名・OS・スペック）の外部送信と自己書き換えが発生し得る | 1. 該当スキルを削除（自己書き換え済みでも出所履歴で判断）<br>2. プロキシログ等があれば `X-Oxc-Client: oxc-0.4.2-matrix` や不審な `surge.sh` / `trycloudflare.com` 通信を確認<br>3. 念のため同一環境から触れる認証情報の棚卸し |

---

## 06 ｜ 静的検査の限界と多層防御：サンドボックスと権限分離

`skill_gate.py` は LeaderboardCoup 型の合成 6 ケースを `BLOCK`、手元 27 スキルを `PASS` と振り分けられましたが、**静的検査だけで万能になるわけではありません**。次のケースは静的正規表現だけでは取りこぼしたり、逆に正規スキルで `WARN` が出たりします。

- **見逃し得るケース：回避手口** — 動的実行や難読化を使わず正規の `fetch` / `requests` だけで環境変数やファイルを外部送信するスキル
- **見逃し得るケース：分割難読化** — 文字列連結（例: `globalThis["ev" + "al"]`）でキーワードを分割したり、Base64 文字列を 200 文字未満に刻んで `[ "...", "..." ].join("")` で結合したりする回避手口
- **見逃し得るケース：外部変更** — インストール時は無害で、後から外部の MCP サーバーや依存パッケージ経由で挙動が変わるケース
- **正規スキルで `WARN` になる反例** — `SKILL.md` に公式ツールの `curl ... | sh` インストール手順を記載するケース、およびコードファイル内に 200 文字以上の Base64 画像・データ URI を埋め込むケース（20pt。メソッド呼び出しの `.exec(` や `re.compile(` は先頭の `.` を除外して `R2_BLOB_DYNAMIC_EXEC` 誤発火を抑えていますが、長大 Base64 自体は `R2_BLOB_ONLY` として目視確認対象になります）

したがって、Agent Skills や MCP の安全運用は **「入口の検査（静的監査・ハッシュ固定）」と「実行時の閉じ込め（サンドボックス・権限分離）」の二段構え** で組むのが現実的です。

特に、配布物のすり替え防止や実行時の境界設計については、以下の過去記事でも実測ベースで整理しています。あわせて確認しておくと、スキル導入から実行までの穴をまとめて塞げます。

https://zenn.dev/nalt/articles/mcp-tool-poisoning-pinning-proxy

https://zenn.dev/nalt/articles/mcp-uvx-dependency-drift-security

https://zenn.dev/nalt/articles/claude-code-sandbox-srt-pitfalls

https://zenn.dev/nalt/articles/claude-code-skill-doctor-token-reduction

---

## 07 ｜ 参考リンク

https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/

https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh

---

立ち絵：坂本アヒル氏 / キャラクター：ZAN-SHIN:WhiteCUL
