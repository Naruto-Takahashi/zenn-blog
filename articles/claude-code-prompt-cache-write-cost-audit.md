---
title: "Claude Codeキャッシュ92%でも入力コスト77%は書き込み：TTL診断"
emoji: "⏱️"
type: "tech"
topics: ["claudecode", "anthropic", "python", "cli", "llm"]
published: false
---

Claude Code の `/usage` で「キャッシュヒット率 90% 超」と表示されているのに、なぜかプランの利用枠や API 料金の減りが早い。そう感じて筆者環境のセッションログ（224 セッション・1,313 ターン）を集計したところ、**トークン数では 92.0% がキャッシュ読み取り（`cache_read`）だったのに、API 公開単価で換算すると入力コストの 76.8%（総コストの 67.4%）が残り 8.0% のキャッシュ書き込み（`cache_creation`）に消えていた** ことが分かりました。

この記事では、なぜ「ヒット率 92%」でも書き込みがコストの大半を食うのかを 2026年12月時点の公式単価と実ログから解剖し、**自分の `~/.claude/projects/` を 1 コマンドで点検して「5分 TTL と 1時間 TTL のどちらが得か」を即判定できる Python 監査スクリプト** と、実際に手元で TTL を切り替えて確かめた設定手順・ハマりどころをまとめます。

:::message
**この記事の結論（2026年12月時点・筆者環境 224 セッション / 1,313 API ターン実測）**

- **検証環境**: macOS / Claude Code `v2.1.308`〜`v2.1.337`（実ログ期間: 2026-11-17〜2026-12-08、TTL 切替実測は `v2.1.337`）
- **見つかった逆転現象**: 全入力トークン 105.2M のうち 92.0%（96.84M）がキャッシュ読み取りだったが、API 公開単価換算の入力コスト `$47.43` のうち **76.8%（`$36.40`）がキャッシュ書き込み** だった。さらに書き込みコストの **95.0%（`$34.57`）が 1時間 TTL（通常入力の 2.0倍）** を占めていた
- **主な無駄 3 パターン**: ①単発 `-p` 等の 1 ターン完結セッション（100 本）が全員 1時間 TTL で書き込まれていた、②メインセッションの 60分超え再開（9 回）だけで `$3.75` が再書き込みされた、③サブエージェントはデフォルト 5分 TTL のため 10分超えの再開（6 回）で全失効していた
- **TTL 判定の結果**: 筆者環境のメイン 216 セッションを 5分 TTL へ変えた場合、5〜60分空きの最悪ペナルティ（`-$3.75`）を差し引いても、入力コストが **純減 $9.22**（20.6% 削減）になる試算。特に単発 `-p` 呼び出しはペナルティ 0 で **37.0% 削減** できる
- **検証していない限界**: 金額は Anthropic の API 公開単価で重み付けした換算目安であり、Pro / Max / Ultra サブスクリプション内部の正確なプラン枠消費式そのものではありません。また 5分 TTL への反実仮想計算は「5〜60分空きのターンではキャッシュ読取分が全量失効する」と保守的に見積もっています
:::

## なぜヒット率92%でも入力コストの77%が書き込みなのか

原因はシンプルです。Claude Code が利用する Anthropic の Prompt Caching（プロンプトキャッシング）では、**キャッシュ読み取りの割引が極端に大きい一方で、キャッシュ書き込みには割増単価が掛かる** ためです。

特に 2026年12月時点の公式価格表（[Prompt caching — Pricing](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#pricing)）を見ると、Claude Sonnet 5.5 と Claude Opus 5.5 ではキャッシュ読み取りが通常入力の **0.05倍（95% 割引）** になっています。これに対して、キャッシュ書き込みは 5分 TTL（Time-To-Live）で **1.25倍**、1時間 TTL で **2.0倍** です。

| モデル | 通常入力 | 5分キャッシュ書込（1.25x） | 1時間キャッシュ書込（2.0x） | キャッシュ読取 | 1時間書込 / 読取の倍率差 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Claude Opus 5.5 | $4.00 / MTok | $5.00 / MTok | $8.00 / MTok | $0.20 / MTok（0.05x） | **40倍** |
| Claude Sonnet 5.5 | $2.00 / MTok | $2.50 / MTok | $4.00 / MTok | $0.10 / MTok（0.05x） | **40倍** |
| Claude Haiku 5.5（10万トークン以下） | $0.10 / MTok | $0.125 / MTok | $0.20 / MTok | $0.01 / MTok（0.10x） | **20倍** |
| Claude Sonnet 4.6（参考） | $3.00 / MTok | $3.75 / MTok | $6.00 / MTok | $0.30 / MTok（0.10x） | **20倍** |

**1時間キャッシュ書き込みの 1 トークンは、キャッシュ読み取り 40 トークン分と同じコスト** です。そのため、トークン数ベースで「92% がキャッシュヒット、8% が新規書き込み」に見えても、単価を掛けた瞬間に比率がひっくり返ります。

![キャッシュヒット率92%でも入力コストの77%は書き込みになる構造図](/images/claude-code-prompt-cache-write-cost-audit/cache-token-vs-cost-gap.png)

筆者環境（224 セッション・1,313 ターン、モデル内訳は Sonnet 5.5 が 1,100 ターン・Opus 5.5 が 201 ターン・Haiku 5.5 が 12 ターン）で合計すると、出力コスト（`$6.62`）を含めた総コスト `$54.05` の中でも、キャッシュ書き込みだけで **67.4%（`$36.40`）** を占めていました。

つまり、Claude Code のトークン消費を減らしたいときに本当に見るべき指標は「キャッシュヒット率（トークン数比）」ではなく、**キャッシュ書き込みの単価と頻度** です。

## 筆者環境224セッションの実ログ解剖で見つかった3つの無駄

Claude Code は `~/.claude/projects/` 配下にセッションごとの JSONL ログを残します。各アシスタント応答の `message.usage` には、次の 4 つの数値がそのまま記録されています（ストリーミング中の途中チャンクが複数行出るため、同じ `requestId` の最終行だけを集計します）。

- `input_tokens`: キャッシュブレークポイント以降の通常入力トークン
- `cache_read_input_tokens`: キャッシュから読み取ったトークン
- `cache_creation.ephemeral_5m_input_tokens`: 5分 TTL で書き込んだトークン
- `cache_creation.ephemeral_1h_input_tokens`: 1時間 TTL で書き込んだトークン

筆者環境の 224 セッション（メイン 216 本・サブエージェント 8 本）を集計したところ、コストを押し上げていたのは次の 3 パターンでした。

### 無駄1：1ターン完結の単発実行100本が全員1時間TTLで書き込んでいた

公式ドキュメント（[How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching#which-ttl-each-request-gets)）では、TTL のデフォルトはリクエストの種類（バケット）と課金形態で次のように決まります。

| リクエストのバケット | Claude サブスクリプション（プラン枠内） | API キー・利用枠外の従量課金・クラウド |
| :--- | :--- | :--- |
| **Main conversation**（対話・`-p` 非対話・Agent SDK） | **1時間**（2.0x） | **5分**（1.25x） |
| **Everything else**（サブエージェント・ワークフロー・compaction 等） | **5分**（1.25x / 一部サーバー制御ヘルパーを除く） | **5分**（1.25x） |

実際に筆者環境のログをセッション長別に集計すると、この仕様の副作用がはっきり出ました。

| セッション長 | 本数 | ターン数 | キャッシュヒット率 | 入力コスト換算 | うち書き込みコスト | 書き込み比率 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 ターン完結 | 100 | 100 | 35.3% | $3.54 | $3.49 | **98.6%** |
| 2〜3 ターン | 11 | 27 | 65.1% | $0.98 | $0.92 | **93.4%** |
| 4〜10 ターン | 91 | 539 | 88.0% | $22.69 | $19.07 | **84.0%** |
| 11〜30 ターン | 15 | 263 | 93.8% | $7.84 | $5.44 | **69.4%** |
| 31 ターン以上 | 7 | 384 | 96.1% | $12.38 | $7.48 | **60.5%** |

注目すべきは **1 ターン完結の 100 セッション** です。構造メタデータを確認すると、うち 97 本が `entrypoint: "sdk-cli"`（`claude -p` などの非対話・単発呼び出し）でした。

非対話の `-p` 実行も「Main conversation」バケットに入るため、サブスクリプション枠内では **次のターンが存在しないのに毎回 1時間 TTL（2.0倍単価）でキャッシュを書き込んでいた** のです。5分 TTL（1.25倍）に比べて書き込み単価を毎回 60% 余計に払っていた計算になります。

さらに 4〜10 ターンの比較的短いセッション（91 本）も、全体の入力コストの約半分（`$22.69` / `$47.43`）を使っており、その 84.0% が書き込みコストでした。

### 無駄2：60分超えのセッション再開たった9回で93.8万トークンを再書き込み

次に、直前ターンのコンテキストが 10,000 トークン以上あったにもかかわらず、次のターンで `cache_read` が直前コンテキストの 80% 未満に落ち込んだ「真のキャッシュ失効」をすべて抽出しました（ファイル読み込み等でコンテキストが純増しただけの正常ターンは除外しています）。

全 1,313 ターンのうち真のキャッシュ失効は **16 回** あり、原因はきれいに 2 つに分かれました。

| 失効パターン | 回数 | 再書き込みトークン | 再書き込みコスト | 特徴 |
| :--- | ---: | ---: | ---: | :--- |
| メインの 60分超え再開 | **9回** | 938,249 | **$3.75** | 会話履歴が 180k〜271k まで膨らんだ後の再開が 3 回で 61.5万トークンを占めた |
| サブエージェントの 5分超え再開 | **6回** | 399,391 | **$1.00** | 11〜14 分後に再開したケースが全滅（デフォルト 5分 TTL のため） |
| その他（60分未満のメイン） | 1回 | 18,129 | $0.07 | 23分後に一部プレフィックスが変化 |

メインセッションで 60 分以上あけて再開した 9 回を見ると、面白い挙動も確認できました。数時間〜数日後に再開しても約 23.5k トークンだけはキャッシュヒットしていたのです。これは別セッションが温めていたシステムプロンプトやツール定義の共通プレフィックスが効いたためで、失効して丸ごと 2.0倍単価で再書き込みされていたのは **そのセッション固有の会話履歴（最大 250k トークン）** でした。

コンテキストが 200k トークン近くまで育ったセッションを翌日にそのまま再開すると、たった 1 ターンで `$0.80〜$1.00` 相当の書き込みコストが吹き飛びます。休憩や日またぎの前に `/compact` を実行しておくか、タスク区切りで `/clear` して別セッションに切るだけで防げるコストです。

### 無駄3：サブエージェントはデフォルト5分TTLのため、10分超え再開で全失効

メインセッション（1,183 ターン）は 100% が 1時間 TTL だった一方、サブエージェント（8 本・130 ターン）は **100% が 5分 TTL** でした。

そのため、同じ「10〜60分空き」でも結果が真逆になっています。

- **メイン**（1時間 TTL・10〜60分空き 6 回）: 23分〜43分空いてもほぼ全量ヒット（`cache_read` 40k〜163k トークン）
- **サブエージェント**（5分 TTL・10〜60分空き 6 回）: 11分〜14分空いただけで 6 回とも失効（47k〜82k トークンを毎回再書き込み）

サブエージェントを後から再開（resume）するワークフローを組んでいる場合、5分を過ぎるとキャッシュが消える点は覚えておくと効きます。

## 自分の環境を30秒で診断するPython監査スクリプト

「自分の使い方では 5分 TTL と 1時間 TTL のどちらが得か」は、作業のテンポ（5〜60分の休憩を挟んで同じセッションへ戻る頻度）によって答えが逆転します。

次の Python スクリプトは、標準ライブラリだけで `~/.claude/projects/**/*.jsonl` を集計し、**①トークン比と単価換算コスト比のギャップ、②セッション長別の書き込み比率、③キャッシュ失効イベント、④5分 TTL と 1時間 TTL のどちらが得かの判定** を一括出力します。

:::message
このスクリプトは `usage`・`timestamp`・`model`・`requestId` だけを参照し、**プロンプト本文・ファイルパス・プロジェクト名は一切読み込まず出力もしません**。
:::

:::details audit_claude_cache.py（標準ライブラリのみ・クリックで展開してコピー）
```python:audit_claude_cache.py
#!/usr/bin/env python3
"""Audit Claude Code prompt cache efficiency and 5m vs 1h TTL tradeoff.

Reads only token usage and timestamp metadata from ~/.claude/projects/**/*.jsonl.
Prompt text, file paths, and project names are never read or printed.
"""
import argparse
import glob
import json
import os
from collections import defaultdict
from datetime import datetime, timedelta, timezone

# Official Anthropic list prices (USD per 1M tokens, as of 2026-12)
# Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
PRICING = {
    "claude-opus-5-5":   {"base": 4.0, "w5m": 5.0,   "w1h": 8.0,  "read": 0.20, "out": 20.0},
    "claude-sonnet-5-5": {"base": 2.0, "w5m": 2.5,   "w1h": 4.0,  "read": 0.10, "out": 10.0},
    "claude-haiku-5-5":  {"base": 0.1, "w5m": 0.125, "w1h": 0.2,  "read": 0.01, "out": 0.50},
    "claude-opus-5":     {"base": 5.0, "w5m": 6.25,  "w1h": 10.0, "read": 0.50, "out": 25.0},
    "claude-sonnet-5":   {"base": 2.0, "w5m": 2.5,   "w1h": 4.0,  "read": 0.20, "out": 10.0},
    "claude-opus-4-6":   {"base": 5.0, "w5m": 6.25,  "w1h": 10.0, "read": 0.50, "out": 25.0},
    "claude-sonnet-4-6": {"base": 3.0, "w5m": 3.75,  "w1h": 6.0,  "read": 0.30, "out": 15.0},
    "claude-haiku-4-5":  {"base": 1.0, "w5m": 1.25,  "w1h": 2.0,  "read": 0.10, "out": 5.0},
}


def get_price(model: str, context_tokens: int) -> dict | None:
    for prefix, price in PRICING.items():
        if model == prefix or model.startswith(prefix + "-"):
            if prefix == "claude-haiku-5-5" and context_tokens > 100_000:
                return {"base": 0.5, "w5m": 0.625, "w1h": 1.0, "read": 0.05, "out": 2.5}
            return price
    return None


def parse_iso(ts: str | None) -> datetime | None:
    if not ts:
        return None
    try:
        return datetime.fromisoformat(ts.replace("Z", "+00:00"))
    except ValueError:
        return None


def load_session_turns(path: str) -> list[dict]:
    dedup = {}
    order = []
    with open(path, "r", encoding="utf-8", errors="ignore") as fp:
        for idx, line in enumerate(fp):
            try:
                obj = json.loads(line)
            except json.JSONDecodeError:
                continue
            msg = obj.get("message")
            if not isinstance(msg, dict) or not isinstance(msg.get("usage"), dict):
                continue
            key = obj.get("requestId") or msg.get("id") or f"line_{idx}"
            if key not in dedup:
                order.append(key)
            dedup[key] = {
                "ts": parse_iso(obj.get("timestamp")),
                "model": msg.get("model", "unknown"),
                "usage": msg["usage"],
            }
    return [dedup[k] for k in order]


def main() -> None:
    parser = argparse.ArgumentParser(description="Audit Claude Code prompt cache logs")
    parser.add_argument("--root", default="~/.claude/projects", help="Claude projects dir")
    parser.add_argument("--days", type=int, default=0, help="Limit to last N days (0=all)")
    args = parser.parse_args()

    cutoff = datetime.now(timezone.utc) - timedelta(days=args.days) if args.days > 0 else None
    files = glob.glob(os.path.join(os.path.expanduser(args.root), "**", "*.jsonl"), recursive=True)

    tot = defaultdict(float)
    by_bucket = defaultdict(lambda: defaultdict(float))
    drops = defaultdict(lambda: defaultdict(float))
    unknown_models = set()
    sim = defaultdict(float)
    sessions = {"main": 0, "subagent": 0}
    dates = []

    for path in files:
        is_sub = f"{os.sep}subagents{os.sep}" in path
        turns = load_session_turns(path)
        if cutoff:
            turns = [t for t in turns if t["ts"] and t["ts"] >= cutoff]
        if not turns:
            continue

        sessions["subagent" if is_sub else "main"] += 1
        n = len(turns)
        bname = (
            "1 turn" if n == 1 else
            "2-3 turns" if n <= 3 else
            "4-10 turns" if n <= 10 else
            "11-30 turns" if n <= 30 else
            "31+ turns"
        )
        by_bucket[bname]["sessions"] += 1

        prev_dt = None
        prev_ctx = 0
        for i, t in enumerate(turns):
            u = t["usage"]
            inp = u.get("input_tokens", 0) or 0
            cc = u.get("cache_creation_input_tokens", 0) or 0
            cr = u.get("cache_read_input_tokens", 0) or 0
            out = u.get("output_tokens", 0) or 0
            ccd = u.get("cache_creation") or {}
            c5 = ccd.get("ephemeral_5m_input_tokens", 0) or 0
            c1 = ccd.get("ephemeral_1h_input_tokens", 0) or 0
            if c5 == 0 and c1 == 0 and cc > 0:
                c5 = cc

            ctx = inp + cc + cr
            p = get_price(t["model"], ctx)
            if not p:
                unknown_models.add(t["model"])
                continue
            if t["ts"]:
                dates.append(t["ts"])

            cost_in = inp * p["base"] / 1e6
            cost_w5 = c5 * p["w5m"] / 1e6
            cost_w1 = c1 * p["w1h"] / 1e6
            cost_rd = cr * p["read"] / 1e6
            cost_out = out * p["out"] / 1e6

            for dst in (tot, by_bucket[bname]):
                dst["turns"] += 1
                dst["inp"] += inp
                dst["c5"] += c5
                dst["c1"] += c1
                dst["cc"] += cc
                dst["cr"] += cr
                dst["out"] += out
                dst["cost_in"] += cost_in
                dst["cost_w5"] += cost_w5
                dst["cost_w1"] += cost_w1
                dst["cost_rd"] += cost_rd
                dst["cost_out"] += cost_out

            gap = (t["ts"] - prev_dt).total_seconds() if (i > 0 and t["ts"] and prev_dt) else -1
            if not is_sub:
                sim["main_in_cost"] += cost_in + cost_w5 + cost_w1 + cost_rd
                sim["main_c1"] += c1
                sim["main_c5"] += c5
                sim["save_1h_to_5m"] += c1 * (p["w1h"] - p["w5m"]) / 1e6
                sim["extra_5m_to_1h"] += c5 * (p["w1h"] - p["w5m"]) / 1e6
                if 300 <= gap < 3600:
                    sim["gap_5_60_turns"] += 1
                    sim["penalty_5m"] += cr * (p["w5m"] - p["read"]) / 1e6
                    if prev_ctx >= 10_000 and cr < prev_ctx * 0.8:
                        sim["saved_if_1h"] += cc * (p["w5m"] - p["read"]) / 1e6

            if i > 0 and gap >= 0 and prev_ctx >= 10_000 and cr < prev_ctx * 0.8:
                if not is_sub and gap >= 3600:
                    r = "main_1h_expired (>=60m)"
                elif not is_sub and gap >= 300 and c5 > 0:
                    r = "main_5m_expired (>=5m)"
                elif is_sub and gap >= 300:
                    r = "subagent_5m_expired (>=5m)"
                else:
                    r = "other_invalidation"
                drops[r]["count"] += 1
                drops[r]["cc"] += cc
                drops[r]["cost"] += cost_w5 + cost_w1

            prev_dt = t["ts"]
            prev_ctx = ctx

    all_in_tok = tot["inp"] + tot["cc"] + tot["cr"]
    if all_in_tok == 0:
        print("No Claude Code usage logs found.")
        return

    in_cost = tot["cost_in"] + tot["cost_w5"] + tot["cost_w1"] + tot["cost_rd"]
    w_cost = tot["cost_w5"] + tot["cost_w1"]
    all_cost = in_cost + tot["cost_out"]

    print("=== Claude Code Prompt Cache Audit (API List Price Estimate) ===")
    if dates:
        print(f"Period    : {min(dates).date()} .. {max(dates).date()}")
    print(f"Sessions  : {sessions['main'] + sessions['subagent']} (main={sessions['main']}, subagent={sessions['subagent']})")
    print(f"API turns : {int(tot['turns']):,}")
    print(f"Tokens    : read={int(tot['cr']):,} ({tot['cr']/all_in_tok*100:.1f}%), "
          f"write={int(tot['cc']):,} ({tot['cc']/all_in_tok*100:.1f}%; 1h={int(tot['c1']):,}, 5m={int(tot['c5']):,}), "
          f"base_in={int(tot['inp']):,}")
    print(f"Input $   : ${in_cost:.2f} -> write=${w_cost:.2f} ({w_cost/in_cost*100:.1f}%), "
          f"read=${tot['cost_rd']:.2f} ({tot['cost_rd']/in_cost*100:.1f}%)")
    print(f"Total $   : ${all_cost:.2f} (output=${tot['cost_out']:.2f}; cache write is {w_cost/all_cost*100:.1f}% of total)")

    print("\n--- By Session Length ---")
    print(f"{'Bucket':<12} {'Sess':>5} {'Turns':>6} {'Hit%':>6} {'Input$':>8} {'Write$':>8} {'Write%':>7}")
    for b in ["1 turn", "2-3 turns", "4-10 turns", "11-30 turns", "31+ turns"]:
        d = by_bucket[b]
        if d["turns"] == 0:
            continue
        ic = d["cost_in"] + d["cost_w5"] + d["cost_w1"] + d["cost_rd"]
        wc = d["cost_w5"] + d["cost_w1"]
        hit = d["cr"] / (d["inp"] + d["cc"] + d["cr"]) * 100
        print(f"{b:<12} {int(d['sessions']):>5} {int(d['turns']):>6} {hit:>5.1f}% "
              f"${ic:>7.2f} ${wc:>7.2f} {wc/ic*100:>6.1f}%")

    print("\n--- Cache Invalidations (prev_ctx >= 10k & read < 80% of prev_ctx) ---")
    for r, d in sorted(drops.items(), key=lambda x: -x[1]["cost"]):
        print(f"  {r:<28} count={int(d['count']):>3}, rewrite={int(d['cc']):>10,} tok, write=${d['cost']:.2f}")

    if sim["main_c1"] >= sim["main_c5"] and sim["save_1h_to_5m"] > 0:
        net = sim["save_1h_to_5m"] - sim["penalty_5m"]
        pct = net / sim["main_in_cost"] * 100 if sim["main_in_cost"] else 0
        verdict = '5m ("promptCacheTtl": "5m")' if net > 0 else '1h (keep default)'
        print("\n--- Main Session TTL Simulation (1h -> 5m, worst-case gap penalty) ---")
        print(f"  Write-rate saving (2.0x -> 1.25x)  : +${sim['save_1h_to_5m']:.2f}")
        print(f"  5m-60m gap miss penalty ({int(sim['gap_5_60_turns'])} turns) : -${sim['penalty_5m']:.2f}")
        print(f"  Net delta                          : ${net:+.2f} ({pct:+.1f}% of main input cost)")
        print(f"  Suggested main TTL                 : {verdict}")
    elif sim["main_c5"] > 0:
        net = sim["saved_if_1h"] - sim["extra_5m_to_1h"]
        pct = net / sim["main_in_cost"] * 100 if sim["main_in_cost"] else 0
        verdict = '1h ("promptCacheTtl": "1h")' if net > 0 else '5m (keep default)'
        print("\n--- Main Session TTL Simulation (5m -> 1h) ---")
        print(f"  5m-60m expiry avoided saving       : +${sim['saved_if_1h']:.2f}")
        print(f"  Extra write cost (1.25x -> 2.0x)   : -${sim['extra_5m_to_1h']:.2f}")
        print(f"  Net delta                          : ${net:+.2f} ({pct:+.1f}% of main input cost)")
        print(f"  Suggested main TTL                 : {verdict}")
    if unknown_models:
        print(f"\nNote: skipped unknown models: {', '.join(sorted(unknown_models))}")


if __name__ == "__main__":
    main()
```
:::

実行は 1 コマンドです（直近 7 日間だけに絞りたいときは `--days 7` を付けます）。

```bash
python3 audit_claude_cache.py
```

筆者環境での実際の出力は次のとおりです。

```text
=== Claude Code Prompt Cache Audit (API List Price Estimate) ===
Period    : 2026-11-17 .. 2026-12-08
Sessions  : 224 (main=216, subagent=8)
API turns : 1,313
Tokens    : read=96,836,613 (92.0%), write=8,374,423 (8.0%; 1h=7,402,919, 5m=971,504), base_in=2,824
Input $   : $47.43 -> write=$36.40 (76.8%), read=$11.02 (23.2%)
Total $   : $54.05 (output=$6.62; cache write is 67.4% of total)

--- By Session Length ---
Bucket        Sess  Turns   Hit%   Input$   Write$  Write%
1 turn         100    100  35.3% $   3.54 $   3.49   98.6%
2-3 turns       11     27  65.1% $   0.98 $   0.92   93.4%
4-10 turns      91    539  88.0% $  22.69 $  19.07   84.0%
11-30 turns     15    263  93.8% $   7.84 $   5.44   69.4%
31+ turns        7    384  96.1% $  12.38 $   7.48   60.5%

--- Cache Invalidations (prev_ctx >= 10k & read < 80% of prev_ctx) ---
  main_1h_expired (>=60m)      count=  9, rewrite=   938,249 tok, write=$3.75
  subagent_5m_expired (>=5m)   count=  6, rewrite=   399,391 tok, write=$1.00
  other_invalidation           count=  1, rewrite=    18,129 tok, write=$0.07

--- Main Session TTL Simulation (1h -> 5m, worst-case gap penalty) ---
  Write-rate saving (2.0x -> 1.25x)  : +$12.96
  5m-60m gap miss penalty (15 turns) : -$3.75
  Net delta                          : $+9.22 (+20.6% of main input cost)
  Suggested main TTL                 : 5m ("promptCacheTtl": "5m")
```

筆者環境では、5〜60分の休憩を挟んで再開したターンが全 1,183 メインターンのうち 15 回しかなく、5分 TTL にした場合の書き込み単価削減（`+$12.96`）が再書き込みペナルティ（`-$3.75`）を大きく上回りました。API キー利用者が同じスクリプトを実行した場合は、自動で逆向き（`5m -> 1h`）の損益判定が出ます。

## 5mと1hどちらを選ぶか：設定方法と優先順位の早見表

監査結果を見て自分の環境に最適な TTL を決める流れを図にまとめました。

![Claude Code のプロンプトキャッシュ TTL 判定フロー](/images/claude-code-prompt-cache-write-cost-audit/ttl-decision-flow.png)

Claude Code `v2.1.242` 以降では、メイン会話とサブエージェント（その他）の TTL を別々に指定できます。設定が複数ある場合は、次の **優先順位（上から強い順）** で最初に一致したものが採用されます。

| 優先順位 | 設定手段 | 対象バケット | 指定できる値 |
| :---: | :--- | :--- | :--- |
| 1 | 環境変数 `FORCE_PROMPT_CACHING_5M=1` | 両方（強制 5分） | `1` |
| 2 | 環境変数 `CLAUDE_CODE_PROMPT_CACHE_TTL` / `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` | メイン / サブエージェント別 | `5m` または `1h` |
| 3 | `settings.json` の `promptCacheTtl` / `subagentPromptCacheTtl` | メイン / サブエージェント別 | `"5m"` または `"1h"` |
| 4 | サブエージェント frontmatter の `experimental.cacheTtl`（`v2.1.248+`） | 該当サブエージェントのみ | `5m` または `1h` |
| 5 | 環境変数 `ENABLE_PROMPT_CACHING_1H=1` | 両方（1時間） | `1` |
| 6 | バケットごとのデフォルト | メイン（サブスク 1h / API 5m）、その他（5m） | 自動 |

### パターン別のコピペ設定レシピ

**① 単発の `-p` スクリプト・自動化ボットだけ 5分 TTL にする（おすすめ・副作用なし）**

対話セッションは 1時間 TTL のまま残し、単発呼び出しだけ環境変数で 5分 TTL に落とす方法です。筆者環境の `sdk-cli`（98 セッション）は 5〜60分空きが 0 回だったため、この 1 行だけで入力コストが 37.0% 減ります。

```bash
CLAUDE_CODE_PROMPT_CACHE_TTL=5m claude -p "この差分を要約して" --output-format json
```

**② 普段の対話も 5分以内完結が中心なら `settings.json` で全体を変更する**

監査スクリプトの `Suggested main TTL` が `5m` になり、10〜45分の離席をほとんどしない場合は `~/.claude/settings.json`（またはプロジェクトの `.claude/settings.json`）に書きます。

```json:~/.claude/settings.json
{
  "promptCacheTtl": "5m"
}
```

逆に、API キー利用者が対話中の 10〜45分休憩で何度も失効している場合は `"promptCacheTtl": "1h"` を指定します。サブエージェントを 5分超あけて resume する運用が多いなら `"subagentPromptCacheTtl": "1h"` を足します。

## 実測で分かったハマりどころ：5mと1hを混在させると初回はキャッシュ0になる

実際に手元の Claude Code `v2.1.337` で、セッションログを汚さない `--no-session-persistence` を付けて 3 回連続で挙動を確かめました。

```bash
# ① デフォルト（サブスク枠内のため 1h TTL）
claude -p "Reply with OK only." --output-format json --no-session-persistence

# ② 環境変数で 5m TTL へ切替（1回目）
CLAUDE_CODE_PROMPT_CACHE_TTL=5m claude -p "Reply with OK only." --output-format json --no-session-persistence

# ③ 同じ 5m TTL で直後に再実行（2回目・別プロンプト）
CLAUDE_CODE_PROMPT_CACHE_TTL=5m claude -p "Reply with YES only." --output-format json --no-session-persistence
```

実際の JSON 出力（`usage` と `total_cost_usd` の抜粋）を比較した結果がこちらです。

| 実行条件 | `ephemeral_1h` | `ephemeral_5m` | `cache_read` | `total_cost_usd` | 挙動のポイント |
| :--- | ---: | ---: | ---: | ---: | :--- |
| ① デフォルト（1h TTL） | 15,304 | 0 | 9,557 | **$0.0622** | 1h 書込単価 `$4.00/MTok` |
| ② `5m` 指定（1回目） | 0 | 24,986 | **0** | **$0.0625** | 1h キャッシュと別枠になり **全量再書込** |
| ③ `5m` 指定（2回目・直後） | 0 | 13,344 | **11,642** | **$0.0346** | **デフォルト比 -44.4%**（5m 枠が温まり `$2.50/MTok`） |

:::message alert
**ハマりどころ：同じディレクトリで 1h と 5m を交互に混ぜない**

② の実測のとおり、1時間 TTL で温まっているプレフィックスがあっても、5分 TTL へ切り替えた初回は `cache_read` が **0** になり、全量（24,986 トークン）を 5分 TTL で新規作成しました。そのため、1 回だけ試しに `5m` を混ぜると却って高くなることがあります。**単発バッチ系は常に `5m` で統一し、対話系は `1h`（または全体 `5m`）で統一する** のがコツです。なお、③ が ① より 44.4% 安くなったのは、書き込み単価の 37.5% 削減に加え、直前の ② が温めた 5m プレフィックス（11,642 トークン）が ① より多くヒットした両方の効果です。
:::

## キャッシュを壊す操作・壊さない操作の早見表

TTL の見直しと合わせて、セッション途中でプレフィックスを壊さない運用を押さえておくと、書き込み回数をさらに減らせます。公式ドキュメント（`v2.1.260` 以降）の仕様を整理しました。

| 操作 | キャッシュへの影響 | 対策・補足 |
| :--- | :--- | :--- |
| `/model` でモデル切替 | **全失効**（モデルごとに別キャッシュ） | セッション開始時にモデルを決める。`opusplan` は Plan 切替のたびに失効する |
| `/fast` のオン・オフ | **全失効**（標準速度と別キャッシュ） | 使うならセッション開始時にオンにする |
| `/compact` の実行 | **会話層のみ再構築**（要約生成自体は warm 中ならキャッシュ読取） | **TTL が切れる前（warm のうち）に打つ**。cold 後に打つと全履歴を未キャッシュで再読込する |
| `/effort` の変更 | **Sonnet 5.5 / Opus 5.5 / Haiku 5.5 は維持**（API キー・サブスク） | Bedrock / Vertex AI 等では失効するため注意 |
| ファイル編集・`CLAUDE.md` 編集 | **維持**（会話末尾へ追記） | 途中でファイルを直してもプレフィックスは壊れない |
| `/rewind` で前のターンへ戻る | **維持**（過去のキャッシュ済みプレフィックスへ戻る） | やり直し時は `/compact` より `/rewind` の方がキャッシュに優しい |
| スキル実行・Plan モード切替 | **維持**（会話メッセージとして追記） | ただし `model:` 指定があるスキルはそのターンだけモデル切替になる |
| 権限モード変更・`Bash(rm *)` 等の deny 追加 | **維持** | ツール名丸ごとの deny（tool search 無効時）だけツール定義が変わって失効する |

:::details 日常運用でキャッシュ書き込みを減らすチェックリスト
- [ ] `python3 audit_claude_cache.py` で直近ログの書き込みコスト比率と `Suggested main TTL` を確認した
- [ ] `claude -p` を使う定期スクリプトやボット呼び出しに `CLAUDE_CODE_PROMPT_CACHE_TTL=5m` を付けた
- [ ] 長い対話セッションを 1時間以上離席する前に、キャッシュが温かい状態で `/compact` を打つ習慣にした
- [ ] タスクが切り替わったら、古い履歴を引きずらず `/clear` でセッションを区切った
- [ ] サブエージェントを 5分以上あけて再開するワークフローでは `subagentPromptCacheTtl: "1h"` を検討した
- [ ] `/usage` の `Prompt cache (main)` 行で `misses` と `likely cause` をときどき確認している
- [ ] そもそも毎回書き込むシステムプロンプト側の無駄（未使用スキル一覧）も減らした
:::

最後のチェック項目にある「書き込むプレフィックス自体を小さくする」手順については、別記事で筆者環境のスキル常時トークンを `/skill-doctor` で 88% 削減した実測手順をまとめています。今回の TTL 最適化と組み合わせると、書き込みの「単価」と「トークン量」の両方から効きます。

https://zenn.dev/nalt/articles/claude-code-skill-doctor-token-reduction

## まとめ

Claude Sonnet 5.5 / Opus 5.5 ではキャッシュ読み取りが 0.05倍と極めて安い反面、1時間 TTL の書き込みはその 40 倍の単価になります。そのため、`/usage` で「キャッシュヒット率 92%」と見えていても、筆者環境の実測では入力コストの **76.8%** が残り 8% のキャッシュ書き込みに消えていました。

まずはこの記事の `audit_claude_cache.py` を手元の環境で 1 回走らせてみてください。5分 TTL と 1時間 TTL のどちらが自分の作業間隔に合うかが、30 秒で数字として出てきます。

## 参考リンク

https://code.claude.com/docs/en/prompt-caching

https://code.claude.com/docs/en/costs

https://platform.claude.com/docs/en/build-with-claude/prompt-caching

https://code.claude.com/docs/en/env-vars

### 関連記事（Claude Code のコスト・運用設計）

https://zenn.dev/nalt/articles/claude-code-skill-doctor-token-reduction

https://zenn.dev/nalt/articles/claude-code-sandbox-srt-pitfalls

https://zenn.dev/nalt/articles/agent-memory-tax-design
