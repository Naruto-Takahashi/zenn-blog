---
title: "Host key verification failed、鍵は一致してるのに弾かれた"
emoji: "🚪"
type: "tech"
topics: ["ssh", "openssh", "security", "linux", "aiagent"]
published: false
---

![Host key verification failed で鍵が一致しているのに弾かれる2つの原因と切り分けの流れ](/images/ssh-host-key-verification-failed-traps/overview-chalkboard.png)

2026年12月、AIエージェントの実行環境から自宅マシンへ `BatchMode=yes` で SSH 接続しようとしたところ、`Host key verification failed.` で止まりました。しかも確認すると、サーバーのホスト鍵フィンガープリント自体は `known_hosts` に登録した値と完全に一致していたのです。

原因は2つ重なっていました。1つは、OpenSSH が環境変数 `$HOME` ではなく passwd エントリ上のホームを見ていたこと。もう1つは、ハッシュ化された `known_hosts` に IP アドレスで登録した鍵へ、ホスト名で繋ぎに行ったことでした。

この記事は、macOS 上の `OpenSSH_10.5p1`（2026年12月時点）で公開ホスト `github.com` を使って6パターンを再現検証した実ログと、OpenBSD 公式マニュアル `ssh(1)`・`ssh_config(5)` に基づいています。`StrictHostKeyChecking=no` に逃げず、安全に原因を切り分けて直す手順をまとめました。

**この記事で手に入るもの**（目次からそのまま飛べます）:

- **01 ｜ `ssh -v` の3行で原因を切り分ける早見表**
- **02 ｜ 罠① OpenSSH は `$HOME` ではなく passwd のホームを見る**
- **03 ｜ 罠② ハッシュ化 `known_hosts` と「IP／ホスト名」の不一致**
- **04 ｜ `StrictHostKeyChecking=no` に逃げない安全な直し方**
- **05 ｜ AIエージェント・CI で SSH するときの安全チェックリスト**

## 01 ｜ `ssh -v` の3行で原因を切り分ける早見表

CI やコンテナ、AIエージェントのように対話入力ができない環境では、接続待ちで固まらないよう `-o BatchMode=yes` を付けて SSH するのが定石です。ところが、既定の `StrictHostKeyChecking=ask` と `BatchMode=yes` を組み合わせると、原因が違っても画面には次の1行しか出ません。

```text:標準エラー出力（OpenSSH 10.5p1 実測）
Host key verification failed.
```

この1行だけでは「見ている `known_hosts` ファイルが違う」「鍵は同じだが宛先名が違う」「サーバーの鍵そのものが変わっている（中間者攻撃や再構築）」のどれなのか見分けられません。まずは `-v` を付けて次の3行だけ確認します。

![ssh -v の3行だけで原因を3択に切り分けるフロー図](/images/ssh-host-key-verification-failed-traps/diagnosis-flow.png)

| 切り分け対象 | 見るコマンド・ログ行 | この症状なら原因はこれ | 次にやること |
| :--- | :--- | :--- | :--- |
| ① 参照ファイル | `ssh -G <宛先> \| grep userknownhostsfile` または `debug1: load_hostkeys: fopen ...` | 想定した `$HOME/.ssh/known_hosts` ではないパスを読んでいる | `UserKnownHostsFile` に絶対パスまたは `${HOME}` を明示する（§02・§04） |
| ② 宛先名の照合 | `debug1: Server host key: ...` の指紋は同じなのに、`No ... host key is known` や `ssh-keygen -F <宛先>` が空振り | 登録時の表記（IP など）と今回の接続先（ホスト名など）がズレている | 接続先表記をそろえるか、`HostKeyAlias` で照合名を指定する（§03・§04） |
| ③ 本物の鍵変更 | `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` と `Offending ... key in ...` | 同じ宛先名に対して別のホスト鍵が返ってきた（再構築または中間者攻撃） | 接続を止め、サーバー管理者に指紋の変更有無を確認する |

自分の環境が今どの `known_hosts` を見に行くかは、実際に接続しなくても `ssh -G`（設定の最終解決値を表示するオプション）で1秒確認できます。まずは手元で次の1コマンドを試してみてください。

```bash:今参照される known_hosts を1秒で確認
ssh -G <接続先ホスト> | grep -iE '^(userknownhostsfile|stricthostkeychecking|hashknownhosts|batchmode)'
```

## 02 ｜ 罠① OpenSSH は `$HOME` ではなく passwd のホームを見る

AIエージェントのサンドボックス、コンテナ、cron、CI ランナーなどでは、作業ディレクトリを分離するために環境変数 `HOME` だけを差し替えてコマンドを実行することがよくあります。

ところが OpenSSH 10.5p1 で `HOME=/tmp/ssh-repro` を指定して `ssh -G` を実行すると、結果はこうなります。

```bash:HOME を差し替えて ssh -G を実行（実測）
$ HOME=/tmp/ssh-repro ssh -F /dev/null -G example.com | grep -i '^userknownhostsfile'
userknownhostsfile /Users/nalt/.ssh/known_hosts /Users/nalt/.ssh/known_hosts2
```

`HOME` を `/tmp/ssh-repro` に変えたのに、`userknownhostsfile` は `/tmp/ssh-repro/.ssh/known_hosts` にならず、ログインユーザーの `/Users/nalt/.ssh/known_hosts` を指したままです。

これは OpenSSH の仕様です。`~/.ssh/known_hosts` のようなチルダ（`~`）表記を展開するとき、OpenSSH 内部の `tilde_expand` は環境変数 `HOME` ではなく、OS のユーザーデータベース（`getpwuid()` で得られる `pw_dir`、いわゆる `/etc/passwd` 上のホームディレクトリ）を参照します。

そのため、「`$HOME/.ssh/known_hosts` に鍵を置いたから大丈夫」と思って `BatchMode=yes` で SSH を走らせると、SSH 側は別のホームを見に行って空振りし、`Host key verification failed.` で静かに落ちます。

:::message
**ひとこと補足**
コンテナやエージェント実行環境で「`echo $HOME` は合っているのに SSH だけ設定を拾わない」という現象が起きたら、まず `ssh -G` で `userknownhostsfile` と `identityfile` の展開先を確かめると、原因をすぐ切り分けられます。
:::

## 03 ｜ 罠② ハッシュ化 `known_hosts` と「IP／ホスト名」の不一致

参照しているファイルが合っているのに弾かれる場合、次に疑うのが「登録時の宛先表記と、接続時の宛先表記のズレ」です。

OpenSSH の `known_hosts` は、公開鍵そのものだけでなく「接続時に指定したホスト名（または IP アドレス）」とペアで照合します。さらに `HashKnownHosts yes` や `ssh-keygen -H` でホスト名部分をハッシュ化していると、ファイルの中身は次のように見えます。

```text:ハッシュ化された known_hosts の例（github.com の公開鍵を IP で登録して実測）
|1|G1zdA4SnbS8znnOvhgNc6YmZNZg=|Xcf92afBPM+AXHSnDjBOZpnID0A= ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

左側の `|1|...` はソルト付き HMAC-SHA1 ハッシュなので、目視しただけでは「これが IP で登録されているのか、ホスト名で登録されているのか」が分かりません。

実際に OpenSSH 10.5p1 で、`github.com` の公開 ED25519 鍵を解決先 IP（実測時は `20.27.177.113`）としてハッシュ登録した `kh_ip_hashed` を作り、ホスト名 `github.com` で接続してみました。

```bash:ssh-keygen -F で宛先名ごとのヒット有無を確認（実測）
# ホスト名で探すと空振り（exit=1）
$ ssh-keygen -F github.com -f /tmp/ssh-repro/kh_ip_hashed
$ echo $?
1

# 登録時の IP で探すとヒット（exit=0）
$ ssh-keygen -F 20.27.177.113 -f /tmp/ssh-repro/kh_ip_hashed
# Host 20.27.177.113 found: line 2
|1|G1zdA4SnbS8znnOvhgNc6YmZNZg=|Xcf92afBPM+AXHSnDjBOZpnID0A= ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl

# ファイル側の鍵フィンガープリントを確認
$ ssh-keygen -lf /tmp/ssh-repro/kh_ip_hashed
256 SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU |1|... (ED25519)
```

この状態で `git@github.com` へ接続すると、サーバーから返ってくる鍵フィンガープリントは完全に一致しているのに、接続は `exit 255` で拒否されます。

```text:宛先名不一致のときの ssh -v ログ（StrictHostKeyChecking=yes 実測）
debug1: Server host key: ssh-ed25519 SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
No ED25519 host key is known for github.com and you have requested strict checking.
Host key verification failed.
```

一方で、本当に別の鍵が返ってきた場合（ダミー鍵を `github.com` として登録して再現）は、次のように明確な警告が出ます。

```text:本当に鍵が変わっていたときの ssh -v ログ（実測）
debug1: Server host key: ssh-ed25519 SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
Offending ED25519 key in /tmp/ssh-repro/kh_wrong_key:1
Host key for github.com has changed and you have requested strict checking.
Host key verification failed.
```

`WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` が出ていないのに弾かれているなら、鍵が変わったのではなく「登録済みの宛先名で見つからなかった」状態です。

:::message
**ひとこと補足**
ハッシュ化された `known_hosts` はファイルが漏れても接続先一覧を隠せる良い仕組みですが、後から「IP とホスト名のどちらで登録したか」を人が読めなくなります。確認するときは目視ではなく `ssh-keygen -F` に任せましょう。
:::

## 04 ｜ `StrictHostKeyChecking=no` に逃げない安全な直し方

`Host key verification failed.` に詰まると、よく `-o StrictHostKeyChecking=no` を付けて回避する例を見かけます。しかし OpenBSD の `ssh_config(5)` が明記している通り、`StrictHostKeyChecking=no` は未登録の鍵を自動追加するだけでなく、**既に登録済みのホスト鍵が変わっていても接続を拒否しません**。中間者攻撃（MITM）に対する検証が丸ごと無効になります。

| 設定値 | 初回接続（未登録の鍵） | 既存ホストの鍵が変わったとき | 用途の目安 |
| :--- | :--- | :--- | :--- |
| `yes` | 拒否 | 拒否 | CI・AIエージェント・本番自動化（事前登録した `known_hosts` と併用） |
| `accept-new` | 自動追加して接続 | 拒否 | 初回のみ自動登録を許したい環境（初回接続時の盗聴リスクは残る） |
| `ask`（既定） | 対話で確認（`BatchMode=yes` では拒否） | 拒否 | 人間の対話端末 |
| `no` | 自動追加して接続 | **拒否しない（危険）** | 使い捨て検証環境以外では使わない |

自動化やエージェント運用で安全に通すには、`StrictHostKeyChecking=yes` を保ったまま次の3点を明示します。

### 1. `UserKnownHostsFile` に絶対パスまたは `${HOME}` を書く

チルダ（`~`）は `getpwuid()` を参照しますが、OpenSSH の `ssh_config` では `UserKnownHostsFile` に環境変数 `${HOME}` を書くと環境変数側の値を展開してくれます。手元の `OpenSSH_10.5p1` でも確認できました。

```bash:UserKnownHostsFile に ${HOME} を書いたときの ssh -G 実測
$ cat <<'EOF' > /tmp/ssh-repro/config_env
Host *
  UserKnownHostsFile ${HOME}/.ssh/known_hosts
EOF

$ HOME=/tmp/ssh-repro ssh -F /tmp/ssh-repro/config_env -G github.com | grep -i '^userknownhostsfile'
userknownhostsfile /tmp/ssh-repro/.ssh/known_hosts
```

環境変数に依存させたくない場合は、CLI オプションや専用 `ssh_config` に `/path/to/known_hosts` のように絶対パスで直接書くのが最も確実です。

### 2. 宛先表記を登録時とそろえる（または `HostKeyAlias` を使う）

基本は、`known_hosts` に登録した宛先名（ホスト名ならホスト名、IP なら IP）と接続先の表記を一致させます。

事情があって接続先はホスト名を使いたいのに、`known_hosts` 側が IP や別名で登録されている場合は、`HostKeyAlias` で「照合に使う名前」を指定できます。先ほど弾かれた `kh_ip_hashed` に対して `-o HostKeyAlias=20.27.177.113` を付けた実測では、`StrictHostKeyChecking=yes` のまま照合が通りました。

```text:HostKeyAlias を明示したときの ssh -v ログ（実測）
debug1: Server host key: ssh-ed25519 SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
debug1: Host '20.27.177.113' is known and matches the ED25519 host key.
debug1: Found key in /tmp/ssh-repro/kh_ip_hashed:2
```

### 3. `IdentityFile` と `IdentitiesOnly yes` も一緒に明示する

`$HOME` と passwd のホームがズレている環境では、`known_hosts` だけでなく秘密鍵（`~/.ssh/id_ed25519` 等）の探索先もズレます。`IdentityFile` に絶対パスを指定し、`IdentitiesOnly yes` を合わせて入れておくと、想定外の鍵が試される事故も防げます。

:::details コピペ用：エージェント・CI 向けの最小 ssh_config テンプレート
```sshconfig:~/.ssh/config（または -F で渡す専用設定）
Host my-home-server
  HostName server.example.internal
  User deploy
  BatchMode yes
  StrictHostKeyChecking yes
  # ~ ではなく絶対パス（または対応版 OpenSSH なら ${HOME}）を明示する
  UserKnownHostsFile /path/to/workspace/.ssh/known_hosts
  IdentityFile /path/to/workspace/.ssh/id_ed25519
  IdentitiesOnly yes
  # 登録時の表記と HostName が違う場合だけ、照合名を明示する
  # HostKeyAlias 192.0.2.10
```
:::

:::details 手元で再現できる検証コマンド（OpenSSH 10.5p1 / github.com の公開鍵を使用）
```bash:repro_ssh_hostkey.sh
#!/usr/bin/env bash
set -euo pipefail

TMPDIR_SSH=$(mktemp -d)
trap 'rm -rf "$TMPDIR_SSH"' EXIT
mkdir -p "$TMPDIR_SSH/.ssh"
chmod 700 "$TMPDIR_SSH/.ssh"

# 1. $HOME を変えても ~ は passwd のホームを参照することを確認
HOME="$TMPDIR_SSH" ssh -F /dev/null -G example.com | grep -i '^userknownhostsfile'

# 2. github.com の公開鍵を IP 名義でハッシュ登録
GH_IP=$(python3 -c "import socket; print(socket.gethostbyname('github.com'))")
ssh-keyscan -t ed25519 github.com 2>/dev/null | sed "s/^github.com/$GH_IP/" > "$TMPDIR_SSH/kh_ip"
ssh-keygen -H -f "$TMPDIR_SSH/kh_ip" >/dev/null 2>&1

# 3. 宛先名不一致で弾かれることを確認（ssh-keygen -F は github.com で exit 1、IP で exit 0）
ssh-keygen -F github.com -f "$TMPDIR_SSH/kh_ip" || echo "github.com: not found"
ssh-keygen -F "$GH_IP" -f "$TMPDIR_SSH/kh_ip"

# 4. HostKeyAlias で StrictHostKeyChecking=yes のまま照合が通ることを確認
ssh -v -F /dev/null -o BatchMode=yes -o StrictHostKeyChecking=yes \
  -o GlobalKnownHostsFile=/dev/null -o UserKnownHostsFile="$TMPDIR_SSH/kh_ip" \
  -o HostKeyAlias="$GH_IP" -o IdentitiesOnly=yes -i /dev/null \
  git@github.com 2>&1 | grep -iE '(Server host key|known and matches|Found key)' || true
```
:::

## 05 ｜ AIエージェント・CI で SSH するときの安全チェックリスト

最後に、エージェント実行環境や CI から SSH を扱うときに確認しておきたい5項目をまとめます。

- [ ] `Host key verification failed.` が出たら、`-o StrictHostKeyChecking=no` を足す前に `ssh -v` と `ssh -G` で3択（ファイル違い／宛先名違い／本物の鍵変更）を切り分けた
- [ ] `UserKnownHostsFile` と `IdentityFile` は `~` 任せにせず、絶対パス（または対応版 OpenSSH の `${HOME}`）で明示した
- [ ] `known_hosts` に登録した宛先表記（IP かホスト名か、ポート番号付きか）と接続コマンドの表記をそろえ、`ssh-keygen -F <宛先> -f <ファイル>` で exit 0 を確認した
- [ ] `StrictHostKeyChecking yes` と `IdentitiesOnly yes` を有効にしたまま接続できることを確認した
- [ ] `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` が出た場合は、自動修正せず管理者に鍵変更の事実を確認した

### 今回の検証で確認していない範囲

本記事の実測は macOS 上の `OpenSSH_10.5p1` かつ単一のユーザー `known_hosts` ファイル（`GlobalKnownHostsFile=/dev/null`）を対象にしています。次の構成は未検証のため、利用している場合は `ssh_config(5)` の該当節を合わせて確認してください。

- `/etc/ssh/ssh_known_hosts`（`GlobalKnownHostsFile`）や `KnownHostsCommand` による動的な鍵取得
- SSH 証明書認証（`@cert-authority` 行）を使ったホスト検証
- `${HOME}` 環境変数展開に未対応の古い OpenSSH バージョン（古い環境では絶対パス指定を使うのが安全です）

AIエージェントにローカル環境や認証情報を触らせるときの権限分離やサンドボックスの落とし穴については、次の過去記事も合わせてどうぞ。

https://zenn.dev/nalt/articles/claude-code-sandbox-srt-pitfalls

https://zenn.dev/nalt/articles/agentic-harness-security-architecture

### 一次ソース・参考資料

https://man.openbsd.org/ssh.1

https://man.openbsd.org/ssh_config.5

https://man.openbsd.org/ssh-keygen.1

---

立ち絵：坂本アヒル氏 / キャラクター：ZAN-SHIN:WhiteCUL
