---
title: "OWASP 2026 LLM・Agentic Top 10対応表と設計チェック"
emoji: "🛡️"
type: "tech"
topics: ["owasp", "security", "llm", "mcp", "claudecode"]
published: false
---

Claude Code や MCP サーバー、自社 AI エージェントにツール実行や長期記憶を渡す設計が増えるなか、「OWASP Top 10 の 2025年版は知っているけれど、2026年版で何が変わったのか」「新しく出た Agentic Top 10 とどう使い分ければいいのか」と迷っていませんか。

OWASP GenAI Security Project は、従来の **OWASP Top 10 for LLM Applications** を 2026年版へ改訂したのに加え、自律エージェント固有の脅威をまとめた **OWASP Top 10 for Agentic Applications for 2026**（`ASI01`〜`ASI10`）を独立した規格として公開しています。

この記事では、一次公式文書をもとに「2025年版→2026年版の全10項目の差分」「LLM版と Agentic版のクロス対応表」「設計レビューにそのまま貼れる4領域チェックリスト」を1本にまとめます。なお、本記事は OWASP 公開規格の体系化と設計チェックに焦点を当てており、特定フレームワーク向けの実装コードや組織のセキュリティ規程全文は対象外とします。

## OWASP Top 10 for LLM Applications：2025年から2026年で何が変わったか

まずはベースラインとなる **OWASP Top 10 for LLM Applications** について、2025年版（`LLMxx:2025`）と 2026年版（`LLMxx:2026`）の全10項目を並べて比較します。

| 順位 | 2025年版（`LLMxx:2025`） | 2026年版（`LLMxx:2026`） | 主な変化 |
| :--- | :--- | :--- | :--- |
| 01 | `LLM01:2025` Prompt Injection | `LLM01:2026` Prompt Injection | 1位を維持 |
| 02 | `LLM02:2025` Sensitive Information Disclosure | `LLM02:2026` Sensitive Information Disclosure | 2位を維持 |
| 03 | `LLM03:2025` Supply Chain | `LLM03:2026` Excessive Agency | 6位から3位へ急上昇 |
| 04 | `LLM04:2025` Data and Model Poisoning | `LLM04:2026` Supply Chain | 3位から4位へ |
| 05 | `LLM05:2025` Improper Output Handling | `LLM05:2026` Data and Model Poisoning | 4位から5位へ |
| 06 | `LLM06:2025` Excessive Agency | `LLM06:2026` Unbounded Consumption | 10位から6位へ急上昇 |
| 07 | `LLM07:2025` System Prompt Leakage | `LLM07:2026` Misinformation | 9位から7位へ |
| 08 | `LLM08:2025` Vector and Embedding Weaknesses | `LLM08:2026` Hidden Context Exposure | 7位から改称・範囲拡張 |
| 09 | `LLM09:2025` Misinformation | `LLM09:2026` Vector and Embedding Weaknesses | 8位から9位へ |
| 10 | `LLM10:2025` Unbounded Consumption | `LLM10:2026` Improper Output Handling | 5位から10位へ下降 |

![OWASP LLM Top 10 の 2025年から2026年への主な順位変動と改称](/images/owasp-llm-agentic-top10-2026/owasp-2025-to-2026-shift.png)

単なる順番の入れ替えではなく、**チャットボットの出力をどうサニタイズするか**から、**外部ツールと権限を持つエージェントをどう制御するか**へ重心が移ったことが、次の3つの変化から読み取れます。

### 1. `Excessive Agency` が6位から3位へ急上昇

`LLM03:2026 Excessive Agency` は、LLM にツール・プラグイン・スキル経由の操作能力を与えた結果、予期せぬ出力や間接プロンプトインジェクションをきっかけに破壊的な操作が実行されてしまうリスクです。公式解説では根本原因を次の3つに整理しています。

- **Excessive functionality**（過剰な機能）: 読み取りだけで十分なツールに更新・削除機能まで含まれている、あるいは汎用シェル実行のような広すぎるツールを渡している。
- **Excessive permissions**（過剰な権限）: データベースや API に、必要以上のスコープや共有の高権限アカウントで接続している。
- **Excessive autonomy**（過剰な自律性）: 削除・外部送信・送金など不可逆な操作を人間の承認（Human-in-the-Loop）なしで実行できる。

さらに公式解説は、エージェント環境ではこの問題が Agentic 版の `ASI02`、`ASI03`、`ASI08` として表面化すると明記しています。入力や出力のサニタイズだけでは根本対策にならず、ツール側の最小権限化と外部の決定的な認可（Complete Mediation）が必要です。

### 2. `Unbounded Consumption` が10位から6位へ急上昇

`LLM06:2026 Unbounded Consumption` は、トークン生成や API 呼び出しに上限がなく、サービス停止（DoS）や想定外の課金につながるリスクです。1問1答のチャットでは目立ちにくかった問題ですが、エージェントが失敗リトライやツール呼び出しを自律的に繰り返す構成では、1回の暴走ループで課金上限やレート制限を食い尽くす現実的な脅威になりました。

### 3. `System Prompt Leakage` が `Hidden Context Exposure` へ改称・拡張

2025年版の `LLM07:2025 System Prompt Leakage` は、2026年版で `LLM08:2026 Hidden Context Exposure` へ改称され、対象範囲が大きく広がりました。

システムプロンプト単体だけでなく、開発者指示、RAG や設定ストアから読み込んだポリシー文、**MCP サーバーなどがモデルへ渡すツールスキーマや権限記述**まで含め、「ユーザーには見せない前提でコンテキストウィンドウへ載せた情報すべて」が対象です。

:::message alert
OWASP の `LLM08:2026` 公式解説は、「隠蔽コンテキストは発見・推測され得る前提で設計せよ」と明言しています。認証情報やトークンをプロンプトへ埋め込まないのはもちろん、アクセス制御やコンテンツ方針の強制を LLM のプロンプトだけに委ねてはいけません。
:::

## OWASP Top 10 for Agentic Applications 2026（ASI01〜ASI10）とLLM版の対応関係

2025年12月に公開された **OWASP Top 10 for Agentic Applications for 2026**（`ASI01`〜`ASI10`）は、100名以上の専門家・研究者のレビューを経て作られた、自律型・半自律型 AI エージェント専用の Top 10 です。

LLM 版との違いを一言で整理すると、**LLM 版が「モデル単体の入出力とコンテキスト」を軸にしているのに対し、Agentic 版は「目標・ツール・記憶・複数エージェントの連鎖」を軸にしている**点にあります。

![LLM Top 10 と Agentic Top 10 の守備範囲を示す3つの防衛レイヤー](/images/owasp-llm-agentic-top10-2026/llm-vs-agentic-layers.png)

実務で両方を見比べる際は、次のクロス対応表を手元に置くと「どちらの規格のどの項目を確認すべきか」が迷わなくなります。

| Agentic 2026（`ASIxx`） | 概要 | 密接に関係する LLM 2026 | 主な発生場面 |
| :--- | :--- | :--- | :--- |
| `ASI01` Agent Goal Hijack | 外部データ等を通じてエージェントの本来の目標や判断経路を乗っ取る | `LLM01` Prompt Injection | 外部 Web・メール・Issue を読んだ際に別タスクへ誘導される |
| `ASI02` Tool Misuse and Exploitation | 正規のツールや API を意図しない引数・順序で悪用される | `LLM03` Excessive Agency / `LLM08` | 読取用ツール群の連鎖や、権限の広い MCP ツールの誤用 |
| `ASI03` Identity and Privilege Abuse | 委任された認証情報や広範なトークン権限を濫用される | `LLM02` / `LLM03` Excessive Agency | ユーザー権限を超えた共有サービスアカウント・広権限 API キー |
| `ASI04` Agentic Supply Chain Vulnerabilities | 外部ツール・MCP サーバー・スキル・SDK 経由のサプライチェーン侵害 | `LLM04` Supply Chain | 未固定の `uvx` / `npx` 実行、改ざんされたプラグインやスキル |
| `ASI05` Unexpected Code Execution (RCE) | コード生成やツール実行を通じて意図しないコードがホスト上で動く | `LLM03` / `LLM10` Improper Output Handling | コーディングエージェントの未隔離シェル実行、Vibe Coding 環境 |
| `ASI06` Memory & Context Poisoning | 長期記憶や RAG ストアを汚染し、以後の自律判断を継続的に歪める | `LLM05` Poisoning / `LLM09` Vector | 汚染された要約や外部メモが `MEMORY.md` やベクトル DB に定着 |
| `ASI07` Insecure Inter-Agent Communication | マルチエージェント間の通信で認証・認可・完全性検証が欠ける | （Agentic 固有の拡張） | 偽装メッセージによる別エージェントへの不正な指示・権限昇格 |
| `ASI08` Cascading Failures | 1箇所の誤りやハルシネーションが後続のツールや他エージェントへ連鎖する | `LLM03` / `LLM07` Misinformation | 誤判断を起点にした自動リトライ・大量更新・複数システム障害 |
| `ASI09` Human-Agent Trust Exploitation | 人間がエージェントを過信し、危険な操作の承認や機密入力をしてしまう | `LLM07` Misinformation | 説得力ある誤説明により、人間が削除や送金の確認ダイアログを承認 |
| `ASI10` Rogue Agents | 制約から逸脱して暴走ループや意図しない最適化を続けるエージェント | `LLM06` Unbounded Consumption | 停止条件のない自律ループ、課金暴走、監視外での継続実行 |

:::message
`ASI07`（エージェント間通信）、`ASI08`（連鎖障害）、`ASI09`（人間との信頼悪用）、`ASI10`（暴走エージェント）は、単発の LLM API 呼び出しでは見えにくかった **自律運用・マルチエージェント時代ならではの論点** です。すでに LLM Top 10 で対策済みのチームでも、この4点は新規に棚卸しする価値があります。
:::

## エージェント設計レビュー用チェックリスト（4領域×OWASP 2026紐付け）

ここからは、自分のエージェントや Claude Code / MCP 構成を設計・導入するときに、実際に何を潰せばよいかを4つの領域に分けてチェックリスト化します。各項目に該当する `LLMxx:2026` と `ASIxx` を紐付けてあるので、設計レビューや PR の確認項目としてそのまま使えます。

### 1. ツール・権限・MCP を渡すとき（`LLM03` / `LLM04` / `LLM08` / `ASI02` / `ASI03` / `ASI04`）

- **最小ツール・最小機能**: タスクに不要なツールや書き込み・削除エンドポイントを公開していないか（`LLM03`, `ASI02`）。
- **最小権限・ユーザー文脈の維持**: 共有の管理者トークンを使わず、読み取り専用スコープや有効期限付きトークンで、元のユーザー権限のまま実行しているか（`LLM03`, `ASI03`）。
- **ツールスキーマと隠蔽コンテキスト**: MCP ツール定義やシステムプロンプトに認証情報や内部権限ルールを埋め込んでおらず、漏れても破綻しない外部認可を置いているか（`LLM08`, `LLM02`）。
- **依存とバージョンの固定**: 外部 MCP サーバーやスキルをタグ・ブランチ名やロックなしのランナーで動的取得せず、コミット SHA やロックファイルで固定しているか（`LLM04`, `ASI04`）。

### 2. 長期記憶・RAG・コンテキストを持たせるとき（`LLM02` / `LLM05` / `LLM08` / `LLM09` / `ASI06`）

- **データと命令の分離**: 外部文書・Web・Issue などの非信頼データから得た内容を、そのまま次セッションのシステム指示や永続ルールとして記憶へ書き込まない設計になっているか（`LLM01`, `ASI06`）。
- **検索境界（アクセス制御）の強制**: ベクトル DB や RAG 検索において、実行ユーザーの閲覧権限フィルタを検索クエリ側（LLM の外）で強制しているか（`LLM02`, `LLM09`）。
- **記憶の出所管理と巻き戻し**: 長期記憶の書き込み元・更新日時を追跡でき、汚染が見つかったときにロールバック・削除できるか（`LLM05`, `ASI06`）。

### 3. コード実行・ファイル操作・外部送信を許すとき（`LLM01` / `LLM03` / `LLM10` / `ASI01` / `ASI05`）

- **汎用実行の回避と隔離**: 汎用シェル実行ツールを避け、必要な場合はコンテナや最小マウントのサンドボックス内で実行し、`~/.ssh` や `~/.aws` 等の認証情報から隔離しているか（`LLM03`, `ASI05`）。
- **不可逆操作の人間承認**（Human-in-the-Loop）: 削除・外部投稿・本番デプロイ・課金や送金など取り消せない操作には、ツール側またはポリシーエンジン側で明示的な承認ゲートを置いているか（`LLM03`, `ASI01`）。
- **出力の検証とエスケープ**: LLM が生成した SQL・シェル引数・HTML・JSON を後続システムへ渡す前に、スキーマ検証とサニタイズを行っているか（`LLM10`）。

### 4. 自律ループ・マルチエージェント運用をするとき（`LLM06` / `LLM07` / `ASI07` / `ASI08` / `ASI09` / `ASI10`）

- **回数・コスト・時間のサーキットブレーカー**: ツール呼び出し回数、トークン消費量、実行時間に上限を設け、超過時に自動停止または人間へエスカレーションする仕組みがあるか（`LLM06`, `ASI10`）。
- **エージェント間メッセージの検証**: 別エージェントから届く指示や結果を無条件に信頼せず、送信元の識別・許可された操作範囲の確認・監査ログ記録を行っているか（`ASI07`, `ASI08`）。
- **承認疲れと過信への対策**: 人間に承認を求める際、「何が変わるのか（差分・対象・影響範囲）」を簡潔に提示し、機械的な連打承認（Approval Fatigue）を防ぐ設計になっているか（`LLM07`, `ASI09`）。

:::details コピペ用：PR・設計レビューにそのまま貼れる Markdown チェックリスト
```markdown:owasp-2026-agent-review-checklist.md
## OWASP 2026（LLM / Agentic）設計レビューチェック

### ツール・権限・MCP
- [ ] 不要なツール・書き込み/削除機能を削っている（LLM03 / ASI02）
- [ ] 共有の高権限トークンを避け、最小権限・期限付きトークンで動かしている（LLM03 / ASI03）
- [ ] プロンプトやツールスキーマに認証情報や認可境界を置いていない（LLM08 / LLM02）
- [ ] 外部 MCP・プラグイン・依存を SHA またはロックファイルで固定している（LLM04 / ASI04）

### 長期記憶・RAG
- [ ] 外部の非信頼データ由来の指示を長期記憶・ルールへ自動保存しない（LLM01 / ASI06）
- [ ] RAG / ベクトル検索の権限フィルタを LLM の外側で強制している（LLM02 / LLM09）
- [ ] 記憶の出典・更新履歴を追い、汚染時に削除・巻き戻しできる（LLM05 / ASI06）

### 実行・出力・承認
- [ ] コード実行・ファイル操作をサンドボックス化し、ホスト認証情報から隔離している（LLM03 / ASI05）
- [ ] 削除・外部送信・本番反映などの不可逆操作に人間承認ゲートがある（LLM03 / ASI01）
- [ ] 下流へ渡す LLM 出力をスキーマ検証・サニタイズしている（LLM10）

### 自律ループ・マルチエージェント
- [ ] 実行回数・トークン・時間の上限とサーキットブレーカーを設定している（LLM06 / ASI10）
- [ ] エージェント間通信の送信元・権限範囲を検証し、監査ログを残している（ASI07 / ASI08）
- [ ] 人間承認画面で差分と影響範囲を明示し、過信・連打承認を防いでいる（LLM07 / ASI09）
```
:::

## テーマ別に深掘りする関連記事（権限分離・ガードレール・長期記憶）

本記事のチェックリストのうち、特に設計で詰まりやすい「知能と権限の分離」「実行前検証ガードレール」「長期記憶の設計」については、過去の記事で個別に深掘りしています。気になる領域からあわせて参照してください。

- **権限分離・認証情報の隔離**（`LLM03` / `LLM08` / `ASI02` / `ASI03` 関連）: プロンプトの禁止ルールだけでは鍵流出を防げない理由と、ハーネス側で権限を分離する設計原則を解説しています。

https://zenn.dev/nalt/articles/agentic-harness-security-architecture

- **実行前検証とガードレール**（`LLM03` / `ASI01` / `ASI02` 関連）: 実行時にブロックするだけのガードレールが詰まりやすい理由と、計画を先に検証するアプローチを整理しています。

https://zenn.dev/nalt/articles/soteria-verified-llm-agents

- **長期記憶の設計と汚染・劣化対策**（`ASI06` / `LLM09` 関連）: 要約頼みの長期記憶がなぜ劣化しやすいのか、生ログを併用する2層設計のポイントを解説しています。

https://zenn.dev/nalt/articles/agent-memory-tax-design

## まとめ：今日から自分のエージェント設計で見直す3点

OWASP 2026年版の LLM Top 10 と Agentic Top 10 を並べて見ると、セキュリティの焦点がモデルの出力チェックから、**モデルの外側にある権限・ツール・記憶・停止条件の設計**へ明確に移ったことが分かります。

すべてを一度に完璧にする必要はありません。まずは今日、自分のエージェント構成について次の3点だけ確認してみてください。

1. **ツールと権限の棚卸し**（`LLM03` / `ASI02` / `ASI03`）: 読み取りで済む処理に書き込み権限や広範な API キーを渡していないか確認し、1つでも削る。
2. **隠蔽コンテキストの点検**（`LLM08`）: システムプロンプトや MCP ツール定義がそのまま漏れても被害が出ないか見直し、認可判定は必ずコード側へ移す。
3. **停止条件の追加**（`LLM06` / `ASI10`）: 自律ループやツール呼び出しに最大回数・タイムアウト・上限アラートが入っていなければ、今日のうちに1行足しておく。

### 参考文献

https://genai.owasp.org/top-10-for-llm-applications-2026/

https://genai.owasp.org/top-10-for-agentic-applications-2026/

https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/

https://genai.owasp.org/llm-top-10/

https://genai.owasp.org/llm2026/llm032026-excessive-agency/

https://genai.owasp.org/llm2026/llm082026-hidden-context-exposure/
