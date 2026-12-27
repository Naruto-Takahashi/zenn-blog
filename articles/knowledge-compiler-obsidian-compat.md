---
title: "Knowledge CompilerをうちのObsidianに当てたら、初手で止まった"
emoji: "📚"
type: "tech"
topics: ["obsidian", "claudecode", "googlecloud", "markdown", "aiagent"]
published: false
---

![Knowledge Compilerを既存のObsidianに当てた結果とおすすめ導入ステップ](/images/knowledge-compiler-obsidian-compat/hero-obsidian-conflict.png)

Google Cloud が公開している OSS **Knowledge Compiler**（`GoogleCloudPlatform/knowledge-compiler`）が話題になっています。スライドや PDF、作業ログをローカルの Markdown ライブラリ（**Open Knowledge Format / OKF v0.3**）へ「コンパイル」し、Claude Code や Codex、Gemini CLI、Antigravity といった AI コーディングエージェントの長期記憶として使い回せるツールです。

README には Obsidian でもそのまま読めると書いてあったので、普段 AI エージェントの外部脳として使っている手元の Obsidian Vault に試してみたところ、1 発目の `vault-lint` でエラー終了しました。さらに移行コマンドや日本語検索まで一通り動かしてみると、既存 Vault との相性やハマりどころがはっきり見えてきました。

本記事は 2026 年 12 月下旬時点の `knowledge-compiler` v1.4.6（commit `ab93cc8`）を macOS（Python 3.12 / `uv`）で実測した記録です。この記事を読むと、次の 3 つを手元に持ち帰れます。

- **02 ｜ 既存のObsidianに当てて分かった4つの衝突**：何がエラーになり、何が自動移行できて、どこに罠があるかの比較表
- **03 ｜ 日本語ノートで検索は効く？BM25実測結果**：外部 DB なしで日本語クエリが引けるかの実測ログ
- **05 ｜ 導入前に確認するチェックリストと共存パターン**：既存 Vault を壊さずに試す 3 つの選択肢と判断リスト

:::message
**検証の範囲と限界**
本記事で実測したのは、ローカル CLI の `vault-init` / `vault-lint` / `vault-query` の挙動です。3D WebGL グラフビューア（`vault-graph`）の操作感や、PDF・PowerPoint 抽出（`vault-extract`）の変換精度は検証対象外としています。
:::

## 01 ｜ Knowledge CompilerとOKF v0.3の仕組み

AI エージェントに長期記憶を持たせようとするとき、これまでは「チャット履歴を要約する」か「ベクトル DB に詰めて RAG する」のが定番でした。ただ、要約を重ねるほど細かい事実が抜け落ちやすく、ベクトル DB はローカル環境での運用コストが重くなりがちです。

Knowledge Compiler はその逆をいきます。Open Knowledge Format（OKF v0.3）という仕様に沿って、元の資料を `raw/` にそのまま残しつつ、整理した知識だけを `wiki/` の Markdown ノート群へコンパイルする **2 層構造** を採ります。

![Knowledge Compilerの2層構造（rawとwikiを分けてAIエージェントが検索する流れ）](/images/knowledge-compiler-obsidian-compat/two-layer-architecture.png)

エージェントは最初に約 500 トークンに収まる `index.md` だけを読み、必要なノートへ相対リンクを 1〜2 ホップたどります。この「生ログを壊さず、整理済みノートと分けて持つ」発想は、以前まとめた Memory Tax の 2 層設計とも重なります。

https://zenn.dev/nalt/articles/agent-memory-tax-design

実際に `uv venv` でリポジトリをインストールして驚いたのは、依存パッケージの軽さです。PDF 抽出などの拡張（`[extract]`）を外した基本インストールでは、追加で入った依存は **`pyyaml==6.0.5` の 1 つだけ** でした。SQLite もベクトル DB も外部 API キーも要りません。

リポジトリ同梱のサンプル（`examples/starter-vault`、全 32 Markdown ファイル・うち `wiki/` ノート 21 件）で `vault-lint` と `vault-query` を動かした実測結果がこちらです。

```bash:starter-vault実測
# OKF v0.3 準拠チェック（21ノート・全32ファイル）
$ time .venv/bin/vault-lint examples/starter-vault --strict --json
# -> is_healthy: true, strict_passed: true（実測 0.14 秒）

# インデックスファイル不要の BM25 + 1-hop グラフ検索
$ time .venv/bin/vault-query "BigQuery partition pruning" --vault examples/starter-vault
# -> 10 件ヒット、上位ノートは score=20.0213（実測 0.32 秒）
```

21 ノート規模とはいえ、事前のインデックス構築なしで 0.32 秒でランキング検索が返ってくるのはかなり軽快です。

:::message
**ひとこと補足**
なぜ `raw/` と `wiki/` をわざわざ分けるのかというと、仕様や前提が変わったときに「過去の議事録そのもの」まで書き換えてしまわないためです。原本は `raw/` に固定し、現在の結論だけを `wiki/` 側で更新することで、履歴の改ざんを防いでいます。
:::

## 02 ｜ 既存のObsidianに当てて分かった4つの衝突

「こんなに軽いなら、普段使っている Obsidian Vault にもそのまま当てられるのでは？」と思い、手元の Vault（`10-journal/`、`20-sources/`、`30-notes/` のように数字プレフィックスでフォルダを分けている構成）に、読み取り専用で `vault-lint --strict` を掛けてみました。

結果、1 発目でこう返ってきました。

```json:vault-lint実行結果（既存Vault）
{
  "success": false,
  "error": "Vault wiki directory not found at .../obsidian-vault/wiki",
  "is_healthy": false
}
```

いきなり初手で止まりました。Knowledge Compiler はルート直下に `wiki/` ディレクトリがあることを前提にしており、既存の自由なフォルダ構成をそのまま読み込む作りにはなっていません。

では、`wiki/` フォルダを用意して既存ノートを入れた場合はどうなるでしょうか。一般的な Obsidian 記法（`[[wikilink]]`、`[[リンク|表示名]]`、日本語ファイル名、フロントマターなしのメモ、`type` のない YAML、`sources` が文字列リストのノート、未作成ページへのリンク）をまとめた検証用の小さな Vault（3 ノート＋`raw/` 1 ファイル）を作り、`vault-lint --strict` と自動移行オプション `--fix --migrate-v03 --portable-links` を実測しました。

![自動移行（--fix）で直ることと手動・注意が必要なことの比較](/images/knowledge-compiler-obsidian-compat/four-conflicts-map.png)

実測で浮かび上がった衝突を一覧表にまとめます。

| 衝突ポイント | そのまま `vault-lint --strict` した結果 | 自動移行（`--fix` 系）の挙動 | 実用上の注意点 |
| :--- | :--- | :--- | :--- |
| **1. `wiki/` フォルダ不在** | 即座にエラー終了（`success: false`） | 自動作成されない | 既存フォルダ構成のままでは動かない |
| **2. `[[wikilink]]` と日本語名** | 解決できるリンクは許容、未作成は `broken_links` | `--portable-links` で RFC 3986 相対 `.md` へ変換 | 日本語ファイル名が `%E3%83%...` に変換され、生 Markdown が読みにくくなる |
| **3. `type` 属性・frontmatter 不在** | `conformance_errors` / `missing_frontmatter` | **自動補完されない** | OKF v0.3 では `wiki/` 内ノートに `type` フィールドが必須 |
| **4. `index.md` 不在での自動移行** | 初回は `missing_from_index` なし | `wiki/index.md` を自動生成するが `../index.md` を参照 | ルート `index.md` が無いと **逆に `broken_links` が増える** |

特に見落としやすいのが **2 番の日本語リンク変換** と **4 番の `index.md` の罠** です。

まず、`--portable-links` を実行した前後の差分を見てください。

```diff:wiki/notes/Claude Code設定.md
-普段の運用では [[MCPセキュリティ]] と [[プロンプトキャッシュ|キャッシュ最適化]] を併用している。
+普段の運用では [MCPセキュリティ](MCP%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3.md) と [キャッシュ最適化](%E3%83%97%E3%83%AD%E3%83%B3%E3%83%97%E3%83%88%E3%82%AD%E3%83%A3%E3%83%83%E3%82%B7%E3%83%A5.md) を併用している。
 存在しないリンク [[未作成ページ]] もある。
```

Obsidian のプレビューや GitHub 上では正しくリンクとして開けますが、素のテキストエディタで Markdown を直接読み書きする人にとっては、日本語ファイル名がパーセントエンコードされるのは大きな見た目上の変化になります。なお、まだ存在しない `[[未作成ページ]]` は変換されず、`broken_links` と `wanted_pages` として一覧化されます。

もう 1 つ、ルートに `index.md` を置かないまま `--fix --migrate-v03` を実行したところ、自動生成された `wiki/index.md` と `wiki/notes/index.md` が存在しない上位の `../index.md` へリンクを張ってしまい、`broken_links` が **1 件から 3 件に増えました**。既存フォルダへ途中導入する場合は、先にルート `index.md` を作っておくか、`vault-init` でひな形を作ってからノートを移すのが安全です。

:::details 実測した --migrate-sources の変換前後ログ
`sources:` にパス文字列をそのまま書いているノートへ `--fix --migrate-sources` を当てると、OKF v0.3 の `{id, resource}` 形式へ自動で書き換わります（`--migrate-v03` だけでは変換されません）。

```diff:wiki/notes/MCPセキュリティ.md
 sources:
-  - raw/memo.md
+  - id: memo
+    resource: raw/memo.md
```
:::

## 03 ｜ 日本語ノートで検索は効く？BM25実測結果

海外発のローカル検索ツールで一番心配なのが「英語のスペース区切り前提で、日本語ノートがまったく引っかからないのではないか？」という点です。

さきほどの日本語検証 Vault（3 ノート）に対して、`vault-query` を 5 パターンのクエリで実測しました。

| クエリ | 種類 | ヒット件数 | 1 位のノートとスコア | 備考 |
| :--- | :--- | :---: | :--- | :--- |
| `外部脳` | 日本語単体 | 1 件 | `Claude Code設定.md`（1.6196） | 本文中の語を正確にヒット |
| `外部脳 権限分離` | 日本語複合 | 1 件 | `Claude Code設定.md`（4.0489） | 2 語一致でスコア上昇 |
| `Claude Code キャッシュ` | 英日混在 | 3 件 | `プロンプトキャッシュ.md`（11.3604） | 1-hop 先の `MCPセキュリティ.md` も 0.1540 で取得 |
| `MCP uvx` | 英語のみ | 1 件 | `MCPセキュリティ.md`（1.1315） | 英字トークンを正常検索 |
| `依存ドリフト` | 日本語部分一致 | 1 件 | `MCPセキュリティ.md`（5.6575） | 漢字＋カタカナ複合語もヒット |

意外にも、日本語クエリがすべてしっかりヒットしました。しかも `Claude Code キャッシュ` で検索したときは、クエリの語を直接含まない `MCPセキュリティ.md` まで、リンク元（`Claude Code設定.md`）からの 1-hop グラフ展開で 3 位に拾っています。

なぜ日本語が通るのか `scripts/vault_query.py` の `tokenize_for_bm25` を確認したところ、英単語の CamelCase 分割に加えて **CJK bigram**（日本語などの文字を 2 文字ずつ重ねて切り出す処理）が自前で組み込まれていました。そのため、MeCab のような外部形態素解析器を入れなくても、PyYAML だけの環境で日本語ノートを全文検索できます。

:::message
**ひとこと補足**
BM25 は「その単語がノート内でどれくらい特徴的か」を数えて順位付けする検索手法です。CJK bigram と組み合わせることで、日本語の文章でも外部の検索エンジンやベクトル DB を立てずに、軽量なローカル検索が成立します。
:::

## 04 ｜ 自分の環境で3分で試す安全検証コマンド

いきなり普段使いの Obsidian Vault へ `--fix` を当てるとファイルが書き換わってしまうため、まずは隔離環境で挙動を確かめるのがおすすめです。以下の手順なら、既存データを一切触らずに 3 分で試せます。

```bash:3分検証レシピ（既存Vaultを触らない）
# 1. 一時ディレクトリに clone して最小依存（PyYAMLのみ）で導入
mkdir -p /tmp/kc-trial && cd /tmp/kc-trial
git clone --depth 1 https://github.com/GoogleCloudPlatform/knowledge-compiler.git
cd knowledge-compiler
uv venv .venv && uv pip install --python .venv/bin/python -e .

# 2. 公式 Starter Vault で lint と検索の速さを体感する
.venv/bin/vault-lint examples/starter-vault --strict --json
.venv/bin/vault-query "BigQuery partition pruning" --vault examples/starter-vault

# 3. 新規 OKF v0.3 Vault のひな形を作ってみる
.venv/bin/vault-init --target /tmp/kc-trial/my-first-okf-vault
```

もし自分の既存 Obsidian Vault がどのくらい衝突するか診断したい場合は、**必ず `--fix` を付けずに** 読み取り専用で実行するか、コピーしたフォルダに対して試してください。

```bash:既存Vaultの読み取り専用診断（書き換えなし）
# 既存 Vault に wiki/ があるか・何件のエラーが出るかだけ確認する
.venv/bin/vault-lint /path/to/your-vault --strict --json
```

このコマンドで `Vault wiki directory not found` が出れば、既存構成のままでは使えないことが 1 秒で分かります。すでに `wiki/` がある場合も、`conformance_errors` や `broken_links` の件数を見てから移行の是非を判断できます。

なお、Claude Code や Codex、Antigravity へ 10 個の Agent Skills をまとめて連携したい場合は、動作確認後にリポジトリ内の `kc-install-plugin` や `npx skills add GoogleCloudPlatform/knowledge-compiler -g -a claude-code` を使う手順が公式 README に用意されています。

## 05 ｜ 導入前に確認するチェックリストと共存パターン

今回の検証を踏まえると、すでに Obsidian Vault を運用している開発者には 3 つの選択肢があります。

| パターン | やり方 | メリット | デメリット | 向いている人 |
| :--- | :--- | :--- | :--- | :--- |
| **A. 別 Vault で新規開始（推奨）** | `vault-init` で AI 共有用の専用 Vault を別に作る | 既存 Obsidian を壊さない。`vault-lint --strict` が最初から通る | 個人メモと知識ベースが 2 つに分かれる | まずはプロジェクト単位で試したい人 |
| **B. 既存 Vault 内に `wiki/` を同居** | 既存フォルダは残し、AI に読ませる知識だけ `wiki/` 配下に置く | Obsidian 上で 1 つの Vault として開ける | `index.md` や `raw/` の置き場所を既存ルールと調整する必要がある | 1 つの Vault に集約したい人 |
| **C. 既存 Vault を全面移行** | 既存ノートを `wiki/` へ移し、`type` 付与とリンク変換を行う | 過去ノートも含めて OKF v0.3 に統一できる | 日本語リンクの `%E3...` 化や `type` 手動補完の負担が大きい | ノート数がまだ少なく、英語ファイル名中心の人 |

個人的には、既存の Obsidian Vault をいきなり全面移行するより、**パターン A（プロジェクト専用の別 Vault で始める）** か、**パターン B（AI 共有用の知識だけを `wiki/` に切り出す）** のほうが運用コストを抑えやすいと感じました。既存の個人メモや日記まで厳格な `type` や相対 `.md` リンクへ揃える必要は薄いからです。

最後に、導入を決める前に確認しておきたいチェックリストを置いておきます。

- [ ] 既存の Obsidian Vault をそのまま使うのではなく、まずコピーか `vault-init` の新規 Vault で試したか
- [ ] `wiki/` ディレクトリとルート `index.md` の配置が、普段のフォルダ命名ルールと衝突しないか
- [ ] 日本語ファイル名が多い場合、`--portable-links` で `%E3%83%...` に変換されても許容できるか（許容できないなら英数字スラッグ運用を検討する）
- [ ] `wiki/` 内のノートに `type` フロントマターを必須で付ける運用を、AI エージェントのスキルやテンプレートで自動化できるか
- [ ] PDF や PowerPoint を直接取り込みたい場合、`pip install -e ".[extract]"` で抽出用依存を追加するか決めたか

## 06 ｜ 参考リンク

一次ソースと関連記事はこちらです。

https://github.com/GoogleCloudPlatform/knowledge-compiler

https://github.com/open-knowledge-format/open-knowledge-format

https://okf.md/

https://zenn.dev/nalt/articles/agent-memory-tax-design

---

立ち絵：坂本アヒル氏 / キャラクター：ZAN-SHIN:WhiteCUL
