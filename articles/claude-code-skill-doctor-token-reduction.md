---
title: "Claude Codeのスキル常時トークン88%削減：/skill-doctor手順"
emoji: "🩺"
type: "tech"
topics: ["claudecode", "agentskills", "anthropic", "python", "cli"]
published: true
---

`CLAUDE.md` をスリムに保つために手順を `SKILL.md` （Agent Skills）へ逃がしているのに、なぜか毎ターンのコンテキスト消費がじわじわ重い。そう感じて筆者環境を Claude Code の `/skill-doctor` で点検したところ、ロードされていた **28 スキルのうち 24 個が未使用のまま毎ターン常時ロードされ、約 4,590 トークンを消費し続けていた** ことが分かりました（残る未使用 2 個は手動専用設定のためコスト 0）。

この記事では、筆者環境での実測点検で見つかった 4 つの無駄と、`SKILL.md` ファイルを 1 つも削除せずに筆者環境の常時トークンを **約 4,940 → 約 590 トークン** （88.1% 削減）へ落とした設定手順、そして自分の環境を 1 コマンドで点検できる Python 監査スクリプトをまとめます。

:::message
**この記事の結論（2026年12月時点・筆者環境で 28 スキル点検）**

- **検証環境**: macOS / Claude Code `v2.1.330` / ホームディレクトリ（`~`）基準
- **見つかった無駄**: 28 スキルで毎ターン **約 4,940 トークン** を常時消費。うち未使用のまま常時ロードされていた 24 個が **約 4,590 トークン** （全体の 92.9%）、`claude.ai sync` の自動同期 12 個だけで **約 2,830 トークン** （全体の 57.3%）を占めていた
- **やったこと**: `SKILL.md` を消さずに `skillOverrides` 22 行を追加（ローカル未使用は `"user-invocable-only"`、未使用の同期スキルは `"off"`）
- **結果**: 毎ターンのスキル一覧コストが **約 4,940 → 約 590 トークン** （88.1% 削減）に低下。残るプラグイン 2 個も `/plugin` で停止すれば **約 350 トークン** （92.9% 削減）まで下がる
- **検証していない限界**: `/skill-doctor` が表示する `context` 値は Claude Code 内部の概算値であり、API 課金明細の厳密なトークン数や、`name-only` 化による自動発火精度の変化までは測定していません
:::

## なぜ `SKILL.md` に逃がしても毎ターン消費が増えるのか

Claude Code の Skills は、本文（`SKILL.md` の手順本体）こそ呼び出されるまで読み込まれない「段階的開示（Progressive Disclosure）」を採用しています。しかし、Claude が「どのスキルをいつ使うべきか」を判断できるよう、 **すべてのスキルの名前と `description`（および `when_to_use`）の一覧は毎ターンのシステムプロンプトへ注入** されます。

公式ドキュメント（[Extend Claude with skills](https://code.claude.com/docs/en/skills)）の仕様では、このスキル一覧には次の 2 つの枠が設けられています。

1. **全体予算** (Listing Character Budget): モデルのコンテキストウィンドウの **1%** にスケーリングされる。予算を超えると、使用頻度の低いスキルから順に `description` が丸ごと省略され、名前しか見えない状態になる。
2. **個別上限**: 1 スキルあたりの `description` と `when_to_use` の合算は、全体予算に関わらず **1,536 文字** で切り捨てられる（設定キー `skillListingMaxDescChars` で変更可能）。

つまり、使っていないスキルを放置すると **毎ターンの常時トークンをじわじわ食い続けるだけでなく、全体予算を圧迫して本当に使いたいスキルの説明文まで押し出す** 原因になります。

## 筆者環境を `claude -p "/skill-doctor"` で点検して分かった4つの無駄

Claude Code `v2.1.252` 以降には、各スキルの常時トークンと使用回数を一覧表示する `/skill-doctor` が組み込まれています。対話画面では `/plugin` の Stats タブが開きますが、非対話モード `-p` で叩くとそのまま標準出力へテキストで出てきます。

```bash
cd ~ && claude -p "/skill-doctor"
```

ホームディレクトリで実行したのは、特定リポジトリのプロジェクトスキルを混ぜず、普段すべての作業に乗ってくるユーザー共通コストを測るためです。筆者環境（`v2.1.330`）で実行した内訳を図にまとめました。

![毎ターンのスキル一覧トークン実測（Before 約4,940トークンから After 約590トークンへ88.1%削減）](/images/claude-code-skill-doctor-token-reduction/skill-token-breakdown.png)

実際に集計してみると、想定外の無駄が 4 つ見つかりました。

| ソース（読み込み元） | スキル数 | モデル公開数 | 未使用数（`0×`） | 常時トークン合計 | 全体比 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `claude.ai sync`（自動同期） | 12 | 12 | 12 | 約 2,830 | 57.3% |
| `userSettings`（ローカル未使用） | 12 | 10 | 12※ | 約 1,520 | 30.8% |
| `userSettings`（使用実績あり） | 2 | 2 | 0 | 約 350 | 7.1% |
| プラグイン（`cowork-plugin-management`） | 2 | 2 | 2 | 約 240 | 4.9% |
| **合計** | **28** | **26** | **26** | **約 4,940** | **100%** |

※ローカル未使用 12 個のうち 2 個（`grill-me` / `improve-codebase-architecture`）は frontmatter に `disable-model-invocation: true` が入っていたため、`context` 列は `-`（0 トークン）でした。残る 24 個の未使用スキルで **約 4,590 トークン** （全体の 92.9%）を毎ターン消費していた計算になります。

:::details 実際の `claude -p "/skill-doctor"` 出力（Before 全文）
```text
Skills loaded this session

  skill                                              source                    context  7d tokens   uses  last used
  codebase-design                                    userSettings                 ~100          -     0×  never
  diagnosing-bugs                                    userSettings                  ~60          -     0×  never
  find-skills                                        userSettings                 ~110          -     0×  never
  frontend-design                                    userSettings                  ~70          -     0×  never
  grill-me                                           userSettings                    -          -     0×  never
  improve-codebase-architecture                      userSettings                    -          -     0×  never
  orca-computer-use                                  userSettings                 ~190          -     0×  never
  orchestration                                      userSettings                 ~340          -     0×  never
  pdf                                                userSettings                 ~150          -     0×  never
  skill-creator                                      userSettings                 ~110          -     0×  never
  web-design-guidelines                              userSettings                  ~70          -     0×  never
  xlsx                                               userSettings                 ~320          -     0×  never
  cowork-plugin-management:cowork-plugin-customizer  cowork-plugin-management     ~110          -     0×  never
  cowork-plugin-management:create-cowork-plugin      cowork-plugin-management     ~130          -     0×  never
  anthropic-skills:built-in-browser                  claude.ai sync               ~290          -     0×  never
  anthropic-skills:chrome-browser                    claude.ai sync               ~260          -     0×  never
  anthropic-skills:computer-use                      claude.ai sync               ~320          -     0×  never
  anthropic-skills:deep-research                     claude.ai sync               ~200          -     0×  never
  anthropic-skills:docs                              claude.ai sync               ~340          -     0×  never
  anthropic-skills:docx                              claude.ai sync               ~320          -     0×  never
  anthropic-skills:import-memory                     claude.ai sync                ~60          -     0×  never
  anthropic-skills:morning                           claude.ai sync               ~120          -     0×  never
  anthropic-skills:pdf                               claude.ai sync               ~150          -     0×  never
  anthropic-skills:pptx                              claude.ai sync               ~330          -     0×  never
  anthropic-skills:skill-creator                     claude.ai sync               ~120          -     0×  never
  anthropic-skills:xlsx                              claude.ai sync               ~320          -     0×  never
  orca-cli                                           userSettings                 ~290          -     1×  43 days
  obsidian-brain                                     userSettings                  ~60          -     2×  15 days

10 skills loaded but never used. Each one adds to the system prompt every turn. Disable in /skills, or remove from .claude/skills.
12 skills synced from claude.ai loaded but never used. Each one adds to the system prompt every turn. Disable in /skills, or turn them off on claude.ai — a deleted synced copy is re-downloaded on the next sync.
2 plugin skills loaded but never used, from cowork-plugin-management. Each one adds to the system prompt every turn. Plugin skills can't be turned off individually — disable the plugin in /plugin.
```
:::

特に盲点だったのが次の 4 点です。

### 1. `claude.ai sync` の自動同期 12 個だけで 57.3% を占め、3 組が二重ロードされていた

Claude Code `v2.1.273` 以降では、claude.ai アカウントでログインしていると、アカウント側のスキルが `~/.claude/skills/synced/` へバックグラウンドで自動同期されます。

筆者環境では `anthropic-skills:*` として 12 個（計 約 2,830 トークン）が自動的に読み込まれており、すべて未使用（`0× never`）でした。さらに深刻だったのは、手元の `~/.claude/skills/` にすでに配置していた **`pdf`（約 150）・`xlsx`（約 320）・`skill-creator`（ローカル約 110 / 同期側約 120）の 3 つが `anthropic-skills:*` と丸ごと二重ロード** され、同期側の重複分だけで毎ターン約 590 トークン（ローカル側基準でも約 580 トークン）を浪費していた点です。

:::message alert
`~/.claude/skills/synced/` の中身を手動で `rm` しても解決しません。公式仕様どおり、次回の同期タイミングで再ダウンロードされます。止めるには後述の `skillOverrides` か `syncClaudeAiSkills: false` を使います。
:::

### 2. ローカル未使用 10 個が自動発動モードのまま放置されていた

手元の `~/.claude/skills/` に入れた 14 個のうち、実際に使われていたのは 2 個だけでした。`grill-me` と `improve-codebase-architecture` は `disable-model-invocation: true` が付いていたためコスト 0 でしたが、残る 10 個はデフォルトのまま毎ターン計 約 1,520 トークンを消費していました。

### 3. プラグイン由来スキルは `skillOverrides` で個別に止められない

`cowork-plugin-management` プラグインの 2 スキル（計 約 240 トークン）は `/skill-doctor` の警告文にも出ているとおり、`skillOverrides` の対象外です。削るには `/plugin` からプラグイン単位で無効化する必要があります。

### 4. ディスク上に `.backup` 残骸 3 件と壊れたシンボリックリンクが残っていた

`~/.claude/skills/` を直接スキャンすると、`find-skills.backup` など 3 件の `.backup` ディレクトリと、参照先が消えた壊れたシンボリックリンク（dangling symlink）が `.claude/skills`・`.gemini/skills`・`.agents/skills` の 3 箇所それぞれに 1 件ずつ残っていました。

## 隔離環境で実測した `skillOverrides` 4状態と3つの罠

本番の `~/.claude/` を汚さずに Claude Code `v2.1.330` の正確な挙動を確かめるため、一時ディレクトリ `/tmp/claude-skill-lab` にテスト用スキルを配置し、`--setting-sources project` と `--settings` だけで隔離検証を行いました。

### `skillOverrides` 4状態と frontmatter 2設定の実測比較

まったく同じ **1,000 文字の `description`** を持つ 6 つのスキルを用意し、`skillOverrides` の 4 状態（`"on"` / `"name-only"` / `"user-invocable-only"` / `"off"`）と、frontmatter の 2 設定（`disable-model-invocation: true` / `user-invocable: false`）で `/skill-doctor` の `context` 列を比較した実測結果がこちらです。

![SKILL.md を消さずに選ぶ skillOverrides 4状態の使い分けと実測コスト比較](/images/claude-code-skill-doctor-token-reduction/skill-overrides-matrix.png)

| 設定方法 | 設定値 | モデル公開 | `/` メニュー | 実測コスト（1,000 文字 `description`） |
| :--- | :--- | :--- | :--- | ---: |
| `skillOverrides` | `"on"`（デフォルト） | 名前＋説明文 | 表示 | `~340` トークン |
| `skillOverrides` | `"name-only"` | 名前のみ | 表示 | `< 20` トークン（94% 超削減） |
| `skillOverrides` | `"user-invocable-only"` | なし | 表示（手動実行可） | `-`（**0 トークン**） |
| `skillOverrides` | `"off"` | なし | 非表示（実行不可） | `-`（**0 トークン**） |
| `SKILL.md` frontmatter | `disable-model-invocation: true` | なし | 表示（手動実行可） | `-`（**0 トークン**） |
| `SKILL.md` frontmatter | `user-invocable: false` | 名前＋説明文 | 非表示 | `~340` トークン（**減らない**） |

この隔離検証から、特に引っかかりやすい **3 つの罠** がはっきり見えました。

### 罠1：`user-invocable: false` は常時トークンを 1 トークンも減らさない

名前が似ているため混同しがちですが、`user-invocable: false` は「人間の `/` メニューから隠す」設定であり、Claude 側には引き続きフルの説明文（`~340` トークン）が渡ります。毎ターンの常時コストを 0 にしたい場合は、frontmatter なら **`disable-model-invocation: true`**、設定ファイル側なら **`"user-invocable-only"` または `"off"`** を選びます。

### 罠2：実体コピーの `.backup` フォルダは `name:` が同じでも二重ロードされる

隔離検証で、同じ `name: same-skill` と同じ説明文を持つ `same-skill/` と `same-skill.backup/` を実体コピーとして並べたところ、`/skill-doctor` には両方が別スキルとして載りました。

```text
  same-skill         projectSettings     ~180          -     0×  never
  same-skill.backup  projectSettings     ~190          -     0×  never
```

一方、筆者環境の `~/.claude/skills/find-skills.backup/` が `/skill-doctor` に出なかった理由を `--debug-file` で追うと、次のログが出ていました。

```text
[DEBUG] Skipping duplicate skill 'find-skills.backup' from userSettings (same file already loaded from userSettings)
[DEBUG] Deduplicated 3 skills (same file)
```

Nix（Home Manager）経由のシンボリックリンクがたまたま同一の実体ファイルを指していたため重複排除（same file）で救われていただけでした。通常の `cp -r my-skill my-skill.backup` で実体コピーを残すと、**inode が別になるため重複排除されず、毎ターン二重課金されます**。バックアップを同じ `skills/` ディレクトリ配下に置くのは避けるべきです。

### 罠3：1,536 文字キャップと全体予算超過時の「サイレント縮退」

同じ隔離環境で `description` の長さと全体予算（`SLASH_COMMAND_TOOL_CHAR_BUDGET`）を変えて実測したところ、公式仕様どおりの挙動が確認できました。

- **1,536 文字の個別上限**: 500 文字は `~170` トークン、1,536 文字は `~520` トークン、**3,000 文字でも `~520` トークンで完全に頭打ち** になりました。1,536 文字より後ろは切り捨てられるため、重要なトリガー条件は先頭に書く必要があります。
- **全体予算の超過**: 8 スキルを置いた状態で `SLASH_COMMAND_TOOL_CHAR_BUDGET=500` を渡すと、**8 スキルすべての `context` が `~200` から `< 20`（名前のみ）へ一斉に縮退** しました。未使用スキルで 1% 予算を食い潰すと、いざ使いたいスキルの説明文まで削られて自動発火しなくなります。

## ファイルを消さずに 88% 削減する設定手順（コピペ用）

`SKILL.md` を削除すると、後から使いたくなったときに再インストールする手間がかかります。`skillOverrides` を使えば、**ファイルはディスクに残したまま常時トークンだけを 0 または `< 20` に落とせます**。

### 手順1：本番設定を書き換える前に `--settings` でドライランする

いきなり `~/.claude/settings.json` を書き換える必要はありません。次の形で `skillOverrides` JSON を一時ファイル（例：`/tmp/overrides.json`）に書き、`--settings` で渡せば本番環境を一切変えずに削減幅を実測できます。

```json:overrides.json
{
  "skillOverrides": {
    "codebase-design": "user-invocable-only",
    "diagnosing-bugs": "user-invocable-only",
    "find-skills": "user-invocable-only",
    "frontend-design": "user-invocable-only",
    "orca-computer-use": "user-invocable-only",
    "orchestration": "user-invocable-only",
    "pdf": "user-invocable-only",
    "skill-creator": "user-invocable-only",
    "web-design-guidelines": "user-invocable-only",
    "xlsx": "user-invocable-only",
    "anthropic-skills:built-in-browser": "off",
    "anthropic-skills:chrome-browser": "off",
    "anthropic-skills:computer-use": "off",
    "anthropic-skills:deep-research": "off",
    "anthropic-skills:docs": "off",
    "anthropic-skills:docx": "off",
    "anthropic-skills:import-memory": "off",
    "anthropic-skills:morning": "off",
    "anthropic-skills:pdf": "off",
    "anthropic-skills:pptx": "off",
    "anthropic-skills:skill-creator": "off",
    "anthropic-skills:xlsx": "off"
  }
}
```

この一時ファイルを渡して `/skill-doctor` を実行します。

```bash
cd ~ && claude -p "/skill-doctor" --settings /tmp/overrides.json
```

筆者環境での Before / After 実測結果は次のとおりでした。

| 状態 | モデル公開スキル数 | 毎ターンの常時トークン | 削減幅 |
| :--- | ---: | ---: | :--- |
| Before（初期状態） | 26 / 28 | 約 4,940 トークン | 基準 |
| After（`skillOverrides` 22 行を適用） | 4 / 28 | 約 590 トークン | **約 4,350 削減** （88.1% 減） |
| After＋`/plugin` で未使用プラグイン停止 | 2 / 28 | 約 350 トークン | **約 4,590 削減** （92.9% 減） |

ローカルの 10 スキルは `"user-invocable-only"` なので、必要になった瞬間に `/pdf` や `/frontend-design` と打てばそのまま呼び出せます。対話画面から切り替えたい場合は、`/skills` メニューで対象のスキルを選んで `Space` キーで状態を送り、`Esc` で `.claude/settings.local.json` へ保存できます。

### 手順2：`claude.ai sync` 自体を完全に止めたい場合

個別の `anthropic-skills:*` を `skillOverrides` で `"off"` にする代わりに、同期機能そのものをマシン単位で止めたい場合は、`~/.claude/settings.json` へ次の 1 行を入れます。

```json:~/.claude/settings.json
{
  "syncClaudeAiSkills": false
}
```

:::message
`syncClaudeAiSkills: false` を設定すると、次回の Claude Code 起動時にダウンロード済みの `~/.claude/skills/synced/` 配下のファイルが `~/.claude/skills/.trash/` へ退避され、読み込まれなくなります。特定の同期スキルだけ残したい場合は `skillOverrides` を使い、丸ごと不要なら `syncClaudeAiSkills: false` を使うのが分かりやすいです。
:::

## 自分の環境を1コマンドで点検する横断監査スクリプト

`/skill-doctor` は非常に便利ですが、次の 3 つは見えません。

1. `.claude/skills` だけでなく `.gemini/skills`・`.agents/skills` を併用している場合の壊れたシンボリックリンクや `.backup` 残骸
2. ローカルスキルと `claude.ai sync` の同名重複ペア、および Agent Skills 標準上限（1,024 文字）・Claude Code 上限（1,536 文字）の超過
3. `CLAUDE.md`（推奨 200 行以内）と Auto Memory の `MEMORY.md`（先頭 200 行または 25KB で切り捨て）の肥大化

そこで、Python 標準ライブラリだけで動き、上記の点検に加えて `~/.claude.json` の `skillUsage` から **`skillOverrides` の JSON ドラフトまで自動出力する監査スクリプト** を作りました。

:::details `audit_skills.py` 全文（Python 3.10+ / 標準ライブラリのみ・読み取り専用）
```python:audit_skills.py
#!/usr/bin/env python3
"""Audit Claude Code / Agent Skills context footprint and stale entries."""
from __future__ import annotations

import argparse
import json
import re
from pathlib import Path

SKILL_DIRS = [
    ("claude", Path("~/.claude/skills").expanduser()),
    ("gemini", Path("~/.gemini/skills").expanduser()),
    ("agents", Path("~/.agents/skills").expanduser()),
]
SPEC_DESC_LIMIT = 1024
CLAUDE_DESC_CAP = 1536
MEMORY_LINE_LIMIT = 200
MEMORY_BYTE_LIMIT = 25 * 1024


def parse_frontmatter(text: str) -> dict[str, str]:
    m = re.match(r"^---\r?\n(.*?)\r?\n---", text, re.S)
    if not m:
        return {}
    lines = m.group(1).splitlines()
    data: dict[str, str] = {}
    i = 0
    while i < len(lines):
        kv = re.match(r"^([A-Za-z0-9_-]+):\s*(.*)$", lines[i])
        if not kv:
            i += 1
            continue
        key, val = kv.group(1), kv.group(2).strip()
        if val in ("|", ">", "|-", ">-", "|+", ">+"):
            buf = []
            i += 1
            while i < len(lines) and (lines[i].startswith((" ", "\t")) or not lines[i].strip()):
                buf.append(lines[i].strip())
                i += 1
            data[key] = " ".join(x for x in buf if x)
        else:
            if (val.startswith('"') and val.endswith('"')) or (val.startswith("'") and val.endswith("'")):
                val = val[1:-1]
            data[key] = val
            i += 1
    return data


def load_usage() -> dict[str, int]:
    p = Path("~/.claude.json").expanduser()
    if not p.exists():
        return {}
    try:
        raw = json.loads(p.read_text(encoding="utf-8", errors="ignore"))
        usage = raw.get("skillUsage", {})
        return {k: int(v.get("usageCount", 0)) for k, v in usage.items() if isinstance(v, dict)}
    except Exception:
        return {}


def scan_skill_dir(root: Path) -> dict:
    info = {"exists": root.exists(), "skills": [], "dangling_symlinks": [], "backups": []}
    if not root.exists():
        return info

    real_to_first: dict[str, str] = {}
    for entry in sorted(root.iterdir(), key=lambda p: p.name):
        if entry.name in ("synced", ".trash"):
            continue
        if entry.is_symlink() and not entry.exists():
            info["dangling_symlinks"].append(entry.name)
            continue
        sm = entry / "SKILL.md"
        if not (entry.is_dir() and sm.exists()):
            continue

        fm = parse_frontmatter(sm.read_text(encoding="utf-8", errors="ignore"))
        desc = (fm.get("description", "") + " " + fm.get("when_to_use", "")).strip()
        real_sm = str(sm.resolve())
        is_same_file = real_sm in real_to_first
        if not is_same_file:
            real_to_first[real_sm] = entry.name

        is_backup = any(entry.name.endswith(sfx) for sfx in (".backup", ".bak", ".old", "_backup"))
        if is_backup:
            info["backups"].append({
                "dir": entry.name,
                "same_target_as": real_to_first.get(real_sm) if is_same_file else None,
            })

        info["skills"].append({
            "dir": entry.name,
            "name": fm.get("name", entry.name),
            "desc_chars": len(desc),
            "disable_model": fm.get("disable-model-invocation", "").lower() == "true",
            "same_file_dup": is_same_file,
        })
    return info


def scan_synced(claude_root: Path) -> list[dict]:
    synced = claude_root / "synced"
    if not synced.exists():
        return []
    items = []
    for sm in sorted(synced.rglob("SKILL.md")):
        fm = parse_frontmatter(sm.read_text(encoding="utf-8", errors="ignore"))
        desc = (fm.get("description", "") + " " + fm.get("when_to_use", "")).strip()
        skill_name = fm.get("name", sm.parent.name)
        items.append({
            "name": skill_name,
            "qualified": f"anthropic-skills:{skill_name}",
            "desc_chars": len(desc),
        })
    return items


def check_memory_files(cwd: Path) -> list[str]:
    notes = []
    for label, p in [("~/.claude/CLAUDE.md", Path("~/.claude/CLAUDE.md").expanduser()), ("./CLAUDE.md", cwd / "CLAUDE.md")]:
        if p.exists():
            raw = p.read_bytes()
            lines = len(raw.decode("utf-8", errors="ignore").splitlines())
            flag = " [WARN: >200 lines]" if lines > MEMORY_LINE_LIMIT else " [OK]"
            notes.append(f"  {label}: {lines} lines ({len(raw)} bytes){flag}")

    mem_files = sorted(Path("~/.claude/projects").expanduser().glob("*/memory/MEMORY.md"))
    over = 0
    for mf in mem_files:
        raw = mf.read_bytes()
        lines = len(raw.decode("utf-8", errors="ignore").splitlines())
        if lines > MEMORY_LINE_LIMIT or len(raw) > MEMORY_BYTE_LIMIT:
            over += 1
    notes.append(f"  Auto Memory (MEMORY.md): {len(mem_files)} file(s), {over} over 200-line/25KB limit")
    return notes


def main() -> None:
    ap = argparse.ArgumentParser(description="Audit Claude Code skills & memory footprint.")
    ap.add_argument("--emit-overrides", action="store_true", help="Print draft skillOverrides JSON")
    args = ap.parse_args()

    usage = load_usage()
    claude_dir = Path("~/.claude/skills").expanduser()
    claude_scan = scan_skill_dir(claude_dir)
    synced = scan_synced(claude_dir)

    print("=== 1. Cross-tool Skill Directory Scan ===")
    for label, path in SKILL_DIRS:
        res = scan_skill_dir(path) if label != "claude" else claude_scan
        if not res["exists"]:
            continue
        active = [s for s in res["skills"] if not s["same_file_dup"]]
        model_visible = [s for s in active if not s["disable_model"]]
        total_desc = sum(min(s["desc_chars"], CLAUDE_DESC_CAP) for s in model_visible)
        print(f"  [{label}] unique={len(active)}, model_visible={len(model_visible)}, desc_chars={total_desc}, dangling={len(res['dangling_symlinks'])}, backups={len(res['backups'])}")
        for d in res["dangling_symlinks"]:
            print(f"    ! dangling symlink: {d}")
        for b in res["backups"]:
            kind = f"same file as {b['same_target_as']} (deduped)" if b["same_target_as"] else "SEPARATE COPY (double-loaded!)"
            print(f"    ! backup dir: {b['dir']} -> {kind}")

    print("\n=== 2. Claude Code Active Listing Breakdown ===")
    local_active = [s for s in claude_scan["skills"] if not s["same_file_dup"]]
    local_names = {s["name"] for s in local_active}
    all_visible = [
        {"name": s["name"], "desc_chars": s["desc_chars"]}
        for s in local_active if not s["disable_model"]
    ] + [
        {"name": s["qualified"], "desc_chars": s["desc_chars"]}
        for s in synced
    ]
    over_spec = [s for s in all_visible if s["desc_chars"] > SPEC_DESC_LIMIT]
    over_cap = [s for s in all_visible if s["desc_chars"] > CLAUDE_DESC_CAP]
    dup_with_sync = [s["name"] for s in synced if s["name"] in local_names]

    local_desc_total = sum(min(s["desc_chars"], CLAUDE_DESC_CAP) for s in local_active if not s["disable_model"])
    sync_desc_total = sum(min(s["desc_chars"], CLAUDE_DESC_CAP) for s in synced)
    combined_chars = local_desc_total + sync_desc_total

    print(f"  Local skills (model-visible): {sum(1 for s in local_active if not s['disable_model'])} ({local_desc_total} chars)")
    print(f"  claude.ai synced skills     : {len(synced)} ({sync_desc_total} chars)")
    print(f"  Combined listing chars      : {combined_chars} chars (naive chars/4: ~{combined_chars // 4} tok)")
    print(f"  Duplicate names (local vs synced): {len(dup_with_sync)} -> {', '.join(dup_with_sync) or 'none'}")
    over_spec_str = ", ".join(f"{s['name']}({s['desc_chars']})" for s in over_spec) or "none"
    over_cap_str = ", ".join(f"{s['name']}({s['desc_chars']})" for s in over_cap) or "none"
    print(f"  Description > 1,024 chars (spec) : {len(over_spec)} -> {over_spec_str}")
    print(f"  Description > 1,536 chars (cap)  : {len(over_cap)} -> {over_cap_str}")

    print("\n=== 3. CLAUDE.md / Auto Memory Check ===")
    for line in check_memory_files(Path.cwd()):
        print(line)

    if args.emit_overrides:
        overrides: dict[str, str] = {}
        for s in local_active:
            if not s["disable_model"] and usage.get(s["name"], 0) == 0:
                overrides[s["name"]] = "user-invocable-only"
        for s in synced:
            if usage.get(s["qualified"], 0) == 0 and usage.get(s["name"], 0) == 0:
                overrides[s["qualified"]] = "off"
        print("\n=== 4. Draft skillOverrides (for ~/.claude/settings.json) ===")
        print(json.dumps({"skillOverrides": overrides}, indent=2, ensure_ascii=False))


if __name__ == "__main__":
    main()
```
:::

筆者環境（ホームディレクトリ）で実際に `python3 audit_skills.py --emit-overrides` を実行した結果がこちらです（個人用スキル名のみ `<private-skill>` に伏せています）。

```text
=== 1. Cross-tool Skill Directory Scan ===
  [claude] unique=14, model_visible=12, desc_chars=5381, dangling=1, backups=3
    ! dangling symlink: <private-skill>
    ! backup dir: find-skills.backup -> same file as find-skills (deduped)
    ! backup dir: frontend-design.backup -> same file as frontend-design (deduped)
    ! backup dir: web-design-guidelines.backup -> same file as web-design-guidelines (deduped)
  [gemini] unique=11, model_visible=9, desc_chars=2970, dangling=1, backups=0
    ! dangling symlink: <private-skill>
  [agents] unique=14, model_visible=12, desc_chars=5381, dangling=1, backups=0
    ! dangling symlink: <private-skill>

=== 2. Claude Code Active Listing Breakdown ===
  Local skills (model-visible): 12 (5381 chars)
  claude.ai synced skills     : 12 (8159 chars)
  Combined listing chars      : 13540 chars (naive chars/4: ~3385 tok)
  Duplicate names (local vs synced): 3 -> pdf, skill-creator, xlsx
  Description > 1,024 chars (spec) : 0 -> none
  Description > 1,536 chars (cap)  : 0 -> none

=== 3. CLAUDE.md / Auto Memory Check ===
  ~/.claude/CLAUDE.md: 80 lines (5951 bytes) [OK]
  Auto Memory (MEMORY.md): 1 file(s), 0 over 200-line/25KB limit
```

ここで注目したいのが、単純な文字数 ÷ 4 の概算（約 3,385 トークン）と、先ほどの `/skill-doctor` 実測（プラグイン除く 24 個で約 4,700 トークン）に約 1.4 倍の開きがある点です。日本語テキストのトークン効率やスキル一覧の整形フォーマット分が上乗せされるため、 **ディスク側のゴミや重複は `audit_skills.py` で洗い出し、正確な常時トークンは `claude -p "/skill-doctor"` で確認する** のが最も確実です。

## 月1回の棚卸しチェックリスト

スキルや記憶ファイルを増やしたあとに見返すためのチェックリストです。

- [ ] `claude -p "/skill-doctor"` で `0× never` のスキルと `context` 合計を確認した
- [ ] `claude.ai sync`（`anthropic-skills:*`）とローカルの `~/.claude/skills/` で同名スキルが二重ロードされていないか確認した
- [ ] 手動実行（`/skill-name`）で足りるスキルを `"user-invocable-only"` または `disable-model-invocation: true` にした
- [ ] `user-invocable: false` をコスト削減目的で誤用していないか確認した
- [ ] `~/.claude/skills/` に `.backup` 実体コピーや壊れたシンボリックリンクが残っていないか確認した
- [ ] 未使用プラグインのスキルが常時ロードされていないか `/plugin` で確認した
- [ ] `~/.claude/CLAUDE.md`（推奨 200 行以内）と `MEMORY.md`（200 行 / 25KB 上限）が上限を超えていないか確認した

## まとめ

`SKILL.md` は本文こそ遅延読み込みされますが、メタデータ一覧は毎ターンのシステムプロンプトへ乗り続けます。筆者環境でも、普段意識していなかった `claude.ai sync` の 12 スキルとローカル未使用 10 スキルだけで、スキル常時コストの 9 割超を消費していました。

まずは自分の環境で `claude -p "/skill-doctor"` を 1 回実行してみてください。ファイルを消さなくても、`skillOverrides` を数行足すだけで毎ターンのコンテキスト消費と予算圧迫を大きく減らせます。

## 参考リンク

https://code.claude.com/docs/en/skills

https://code.claude.com/docs/en/memory

https://agentskills.io

### 関連記事（Claude Code の運用・コンテキスト設計）

https://zenn.dev/nalt/articles/claude-code-prompt-cache-write-cost-audit

AGENTS.mdとCLAUDE.local.mdを併用するときの読み込み条件は、次の記事で確認しています。

https://zenn.dev/nalt/articles/claude-code-agents-md-loading

https://zenn.dev/nalt/articles/claude-code-sandbox-srt-pitfalls

https://zenn.dev/nalt/articles/agent-memory-tax-design

