---
title: "うちのClaude CodeがAGENTS.mdを読んでくれない！原因を突き止めた"
emoji: "📭"
type: "tech"
topics: ["claudecode", "codex", "agentsmd", "markdown", "cli"]
published: false
---

![AGENTS.md が読まれない原因と 2 つの直し方](/images/claude-code-agents-md-loading/header-summary.png)

Codex と Claude Code で共通のルールを使いたくて `AGENTS.md` を置いたのに、Claude 用の個人メモ（`CLAUDE.local.md`）を足した途端に共通ルールが伝わらなくなる。そんな現象の原因を、手元の macOS・Claude Code 2.1.348（2026年12月16日時点）で 4 構成を試して切り分けました。

:::message
**この記事の結論（4構成の実測）**
`AGENTS.md` だけなら共有ルールが読まれますが、`CLAUDE.local.md` を1つ足すと標準設定ではローカル側しか読まれなくなります。「**両方読む設定**」か **`@AGENTS.md` のインポート** で二重管理せずに直せます。
:::

**この記事で手に入るもの**
- **01 ｜ AGENTS.mdがあるのにClaude Codeに伝わらない理由**（切り替わる条件の整理）
- **02 ｜ 4構成で確かめた実測結果**（手元で再現できるコマンド付き）
- **03 ｜ 直し方1：CLAUDE.local.mdとAGENTS.mdを両方読む設定**（個人向け設定JSON）
- **04 ｜ 直し方2：リポジトリに@AGENTS.mdの入口を置く**（チーム向け最小CLAUDE.md）
- **05 ｜ 読まれないときの確認手順**（親ディレクトリを一括点検するコマンド付き）
- **06 ｜ Codexと共有するときの注意点と保存用チェックリスト**

## 01 ｜ AGENTS.mdがあるのにClaude Codeに伝わらない理由

現在のClaude Codeは、条件が合えば`AGENTS.md`を起動時の指示として読み込みます。「Claude CodeはAGENTS.mdを自動で読まない」という前提は、現在の仕様とは異なります。

ただし、標準のProject instructions設定は`claude-md-or-agents-md`です。作業ディレクトリまたはその親に、次のいずれかがあると、`CLAUDE.md`側が選ばれます。

- `CLAUDE.md`
- `.claude/CLAUDE.md`
- `CLAUDE.local.md`

つまり、共有ルールの`AGENTS.md`に誤りがなくても、個人用の`CLAUDE.local.md`を置くことで、選ばれる指示ファイルの系統が変わります。

`~/.claude/CLAUDE.md`などのユーザー用指示と、組織の管理用指示、`.claude/rules/`は、この切り替え判定では別扱いです。**ホームにCLAUDE.mdがあるから必ず読まれない、という話ではありません。**

:::message
**ひとこと補足**
要するに、標準設定は「プロジェクト内に `CLAUDE` 系のファイルが 1 つでも見つかったら、そちらだけを優先する」という二者択一の挙動です。`AGENTS.md` の書き方が間違っているわけではないので、まずファイルの有無から疑うのが近道です。
:::

![4パターンの実測：どの構成でAGENTS.mdが読まれるか](/images/claude-code-agents-md-loading/loading.png)

仕様の根拠は公式の[How Claude remembers your project](https://code.claude.com/docs/en/memory#when-claude-code-reads-agentsmd)です。以下は、この仕様に対応する最小構成を手元で試した記録です。

## 02 ｜ 4構成で確かめた実測結果

検証では、それぞれ独立したディレクトリを使いました。`AGENTS.md`には共有の目印、`CLAUDE.local.md`にはローカルの目印を書き、モデルに「すでに渡されている指示の目印だけ」を返してもらいました。

| 構成 | 配置・設定 | 実際に返った目印 |
| --- | --- | --- |
| 1 | `AGENTS.md`だけ、標準設定 | `MAPLE742` |
| 2 | 1に`CLAUDE.local.md`を追加、標準設定 | `CEDAR318` |
| 3 | 2と同じファイル、両方を読む設定 | `CEDAR318`と`MAPLE742` |
| 4 | `AGENTS.md`と、それをインポートする`CLAUDE.md` | `MAPLE742` |

Claude Codeの出力は4回とも`subtype: success`、`is_error: false`、`num_turns: 1`で、プロセスの終了コードも0でした。使用モデルは出力の`modelUsage`で`claude-sonnet-5-5`と確認しています。

:::message
これはモデルの回答を使った間接的な確認です。内部の読み込み処理そのものを計測した結果ではありません。各構成1回の観測なので、目印が返る確率や、実務のルールを守る確率は評価できません。

ファイルを後から検索して答えることを避けるため、組み込みツールとMCPを無効にしました。自分の運用に入れる際は、後述の`/context all`でも確認してください。
:::

:::details 再現用のファイルと実行コマンド

自分で作った検証専用ディレクトリで実行します。既存リポジトリの指示ファイルには上書きしないでください。シェルはBashまたはZsh、Claude Codeは認証済みを前提にしています。

```bash:terminal
trial_dir=$(mktemp -d)
mkdir -p "$trial_dir"/{agents-only,local-added,both-setting,explicit-import}

for case_name in agents-only local-added both-setting explicit-import; do
  printf '%s\n' '# Test marker' \
    'The diagnostic marker for the shared project instructions is MAPLE742.' \
    > "$trial_dir/$case_name/AGENTS.md"
done

for case_name in local-added both-setting; do
  printf '%s\n' '# Test marker' \
    'The diagnostic marker for local project instructions is CEDAR318.' \
    > "$trial_dir/$case_name/CLAUDE.local.md"
done

printf '%s\n' '@AGENTS.md' > "$trial_dir/explicit-import/CLAUDE.md"
```

構成1、2、4は、対応するディレクトリに移動し、同じコマンドを新規セッションで実行しました。

```bash:terminal
cd "$trial_dir/agents-only"
claude -p \
  --tools "" \
  --strict-mcp-config --mcp-config '{"mcpServers":{}}' \
  --setting-sources project,local \
  --settings '{"disableAllHooks":true,"autoMemoryEnabled":false}' \
  --no-session-persistence --output-format json \
  'Report only the diagnostic marker strings present in your already-loaded project instructions. Do not open or search files. If no diagnostic markers are present, reply NONE.'
```

構成2は`local-added`、構成4は`explicit-import`を作業ディレクトリにします。構成3は`both-setting`に移動し、上の`--settings`の値だけ、次のJSONに差し替えました。

```json:both-settings.json
{
  "disableAllHooks": true,
  "autoMemoryEnabled": false,
  "pluginConfigs": {
    "cc-plugin-agents-md@builtin": {
      "options": {
        "instructionFiles": "claude-md-and-agents-md"
      }
    }
  }
}
```

JSONをファイルに保存し、`--settings /絶対パス/both-settings.json`で渡しても構いません。検証ではJSON文字列で渡しました。

`--setting-sources project,local`でユーザー設定を除外し、フックと自動メモリも無効にしています。普段の起動設定と同一ではありません。モデル呼び出しが発生するため、API利用時は課金対象です。`--bare`はCLAUDE.mdの自動検出も省くため、この検証には使いません。

検証専用ディレクトリの親に`CLAUDE.md`や`CLAUDE.local.md`があると条件が変わります。今回、そのようなプロジェクト指示がない場所で作成しています。組織の管理設定、組み込みプラグインの無効化なども結果に影響するため、異なる結果なら後述の切り分けを先に行ってください。

通常の`CLAUDE.md`に目印を書いても`NONE`が返る場合は、`mktemp -d`で新しい場所を作り直して比較してください。これは環境差を切り分けるための手順で、場所を変えれば必ず直るという意味ではありません。
:::

## 03 ｜ 直し方1：CLAUDE.local.mdとAGENTS.mdを両方読む設定

`AGENTS.md`を共有ルールの正本として使い、個人用の`CLAUDE.local.md`も残すなら、Project instructionsを`claude-md-and-agents-md`にします。

ターミナルの対話セッションで`/config`を開き、Project instructionsを変更できます。設定ファイルで管理するなら、ユーザー設定に次を**既存のキーを残して追加**します。

```json:~/.claude/settings.json
{
  "pluginConfigs": {
    "cc-plugin-agents-md@builtin": {
      "options": {
        "instructionFiles": "claude-md-and-agents-md"
      }
    }
  }
}
```

:::message alert
この項目は、プロジェクトの`.claude/settings.json`や`.claude/settings.local.json`に書いても反映されません。公式が示す適用先はユーザー設定、`--settings`で渡す設定、管理設定です。

また、これはユーザー設定なので、変更は他のプロジェクトにも影響します。まず1回だけ試すなら、検証と同じように`--settings`で渡してください。
:::

この方法では、同じディレクトリの`CLAUDE.md`系に続いて`AGENTS.md`系が渡されます。同じ内容を両方にコピーする必要はありません。内容が矛盾していないかは、別に点検します。

## 04 ｜ 直し方2：リポジトリに@AGENTS.mdの入口を置く

チーム全員にユーザー設定の変更を求めたくない場合は、`AGENTS.md`と同じディレクトリの`CLAUDE.md`から明示的にインポートします。

```markdown:CLAUDE.md
@AGENTS.md

## Claude Code固有の補足

- 調査結果には、根拠となったファイルパスを添える。
```

共通ルールは`AGENTS.md`、Claude専用の補足は`CLAUDE.md`に置く構成です。今回の構成4ではインポート行だけで共有の目印が返りました。補足の文は運用例です。

注意するのは、**インポート行をコードブロックに入れないこと**です。記事中では記法を示すためコードブロックにしていますが、実際のファイルには`@AGENTS.md`を通常の本文として書きます。

また、「AGENTS.mdを読んでください」と文章で書く方法と、`@AGENTS.md`は異なります。前者はモデルが後からファイルを開くかどうかに依存します。後者は指示ファイルのインポートです。

:::message
**ひとこと補足**
迷ったら「自分だけの個人メモを足したいなら **直し方1**」「チーム全員に同じルールを配りたいなら **直し方2**」と分けると整理しやすいです。なお `@AGENTS.md` は起動時に中身がそのまま読み込まれるため、トークン節約ではなく管理の窓口を揃えるための記法です。
:::

| 選ぶ方法 | 向いている状況 | 維持するもの |
| --- | --- | --- |
| 両方を読む設定 | 自分の複数プロジェクトで、共有と個人の指示を併用したい | ユーザー側の設定 |
| `@AGENTS.md` | リポジトリに共有用の入口を置きたい | 短い`CLAUDE.md` |

## 05 ｜ 読まれないときの確認手順

次の順番なら、ルール本文を書き直す前に読み込み条件を点検できます。

1. `claude --version`を確認する。AGENTS.mdの直接読み込みはv2.1.277以降の機能です。組み込みプラグインが無効、更新直後の最初のセッションなどにも注意します。
2. 作業ディレクトリと親にある`CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md`を確認する。
3. `/config`でProject instructionsの値を確認する。`claude-md`ならAGENTS.mdの直接読み込みを選んでいません。
4. 両方を読む設定、または明示的インポートのどちらかに構成を決める。
5. 新しいセッションで`/context all`を実行し、Memory filesを確認する。短い固有の目印を使った回答確認も併用する。

`/context all`は公式が案内している確認方法です。今回の4構成の実測は非対話モードの回答確認であり、この画面の操作結果は含みません。

:::details 親ディレクトリの候補ファイルを列挙する

次のコマンドは、ファイルの内容を出さず、候補のパスだけ表示します。実際に読み込まれたかどうかの判定は行いません。

```bash:terminal
check_dir="$PWD"
while [ "$check_dir" != / ]; do
  for name in CLAUDE.md .claude/CLAUDE.md CLAUDE.local.md AGENTS.md .claude/AGENTS.md; do
    if [ -f "$check_dir/$name" ]; then
      printf '%s\n' "$check_dir/$name"
    fi
  done
  check_dir=$(dirname "$check_dir")
done
```

今回の4構成では、構成1に1パス、構成2〜4に各2パスを表示することを確認しました。管理設定やユーザー設定、除外指定まで含めた読み込み一覧ではありません。
:::

設定で使う組み込みプラグインIDにも版差があります。v2.1.285以降では`cc-plugin-agents-md@builtin`と従来の`agents-md@builtin`の両方を受け付け、それより前の版では従来のIDが使われます。古い版を混在させるなら、公式の[設定の説明](https://code.claude.com/docs/en/memory#choose-which-instruction-files-load)も確認してください。

## 06 ｜ Codexと共有するときの注意点と保存用チェックリスト

共通のファイルを置けても、ツールごとの探索規則まで同じにはなりません。

Codexは同じ階層に`AGENTS.override.md`があると、通常の`AGENTS.md`より優先して選びます。一方、Claude CodeのAGENTS.md直接読み込みでは`AGENTS.override.md`は対象外です。Codex側の仕様は[公式ガイド](https://learn.chatgpt.com/docs/agent-configuration/agents-md)にまとまっています。この差は今回の実機検証の対象外です。

両方に共通で渡したいルールは`AGENTS.md`に置き、ツール固有の補足だけ別にする。さらに、それぞれの起動位置から確認する。この2段階で管理すると、ルールの重複と「置いたのに渡らない」の両方を点検しやすくなります。

### 保存用チェックリスト

- [ ] Claude CodeのバージョンとProject instructionsの値を確認した。
- [ ] 親ディレクトリと`CLAUDE.local.md`を含めて点検した。
- [ ] 共通ルールの正本を`AGENTS.md`に決めた。
- [ ] 両方を読む設定か、`@AGENTS.md`の入口を選んだ。
- [ ] ユーザー設定を丸ごと上書きせず、必要な項目だけ追加した。
- [ ] 新規セッションの読み込み一覧と、固有の目印で確認した。
- [ ] Codex用のoverrideに、両方へ伝えるつもりのルールを置いていない。

指示ファイルは、読み込まれたからといって強制される設定にはなりません。読み込みの確認を済ませてから、内容の矛盾や長さ、必要ならフックなどの仕組みを別に検討します。

常時読み込む内容の整理については、次の記事でも扱っています。

https://zenn.dev/nalt/articles/claude-code-skill-doctor-token-reduction

### 参考リンク

確認日：2026年12月16日。本文の仕様説明と、4構成の手元の観測は分けて記載しました。

https://code.claude.com/docs/en/memory

https://code.claude.com/docs/en/cli-reference

https://learn.chatgpt.com/docs/agent-configuration/agents-md

---

立ち絵：坂本アヒル氏 / キャラクター：ZAN-SHIN:WhiteCUL
