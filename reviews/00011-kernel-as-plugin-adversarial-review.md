---
id: REV-00011
title: AIDD の考え方をプラグインとして配る構想に対する敵対レビュー
status: active
last_reviewed: 2026-08-25
owners:
  - TeramachiShunsuke
tags:
  - reviews
  - adversarial
  - plugins
  - delivery
related:
  - EVID-00037
  - EVID-00015
  - EVID-00029
  - EVID-00009
  - ADR-00009
  - ADR-00011
  - ADR-00017
  - ADR-00019
  - ADR-00023
  - PB-00017
  - PB-00021
---

# AIDD の考え方をプラグインとして配る構想に対する敵対レビュー

- 期間: 2026-08-25 — 2026-08-25
- 範囲: commit `0db582e` 時点の知識ベース全体。前提は運用者の提案「この考え方をプラグインとするのはどうか」。判断材料は [EVID-00037](../evidence/00037-plugin-formats-carry-skills-and-mcp-not-the-corpus.md)（プラグイン規格の観測）と、既存の配布に関する決定（[ADR-00009](../adr/00009-skills-as-playbook-entrypoints.md) / [ADR-00011](../adr/00011-cross-tool-agent-integration.md) / [ADR-00019](../adr/00019-kernel-and-project-layers.md) / [ADR-00023](../adr/00023-pf-first-step-agent-callable-client.md)、[PB-00021](../playbook/00021-embed-workflow-in-spec-repo.md) 手順 7、[OQ-00041](../ledger/open-questions.md)、[roadmap](../ledger/roadmap.md) 2-2）
- 実施者: 同一セッションのエージェント。賛成論を先に立て、そのうえで反対の等級付けを行った

## きっかけ

kernel の skill を案件リポへどう届けるかは [OQ-00041](../ledger/open-questions.md) として未決で、roadmap 2-2 は選択肢を「URL 参照 / コピー / submodule」の 3 つに置いていた。運用者はここに 4 つ目の案を出した。すなわち、この働き方そのものをプラグインとして配る、である。2026-08 にはオープン標準 Agent Plugins 1.0.0 が出て、Cursor と Claude Code はそれぞれのプラグイン形式とマーケットプレイスを持つ（EVID-00037）。器は確かに存在する。

## まず構想を 3 つに分解する

「プラグインとする」は 1 つの案ではない。運べる中身が違う 3 案に分かれ、評価も別になる。

| 案 | 中身 | 一言 |
| --- | --- | --- |
| A | 現状維持。案件 `AGENTS.md` に kernel の URL（またはローカル clone のパス）を書く | 発見性が人任せ |
| B | 入口だけのプラグイン。案件向け skill の部分集合と、kernel を読む MCP アダプタ | 検討に値する |
| C | kernel 全体をプラグイン化。`playbook/` `templates/` `.github/scripts/` まで同梱して版付きで配る | 正本が二重化する |

以降、賛成論は主に B と C に、反対は C に厳しく、B には条件として当たる。

## 賛成側の論点（先に強い形で立てる）

| # | 論点 | 効き方 |
| --- | --- | --- |
| A1 | 既存 3 択はどれも欠点を抱えている。URL 参照はネットワークのない harness で読めず（[PB-00021](../playbook/00021-embed-workflow-in-spec-repo.md) 手順 5・失敗時が既にこの状況を想定している）、コピーは skill 本文のドリフトを生み、案件が kernel の CI を複製している場合は `aidd-playbook` 検査で ERROR になる（同 手順 7）。submodule は案件側の日常作業を重くする。プラグインは「案件リポにファイルを増やさず、ローカルには実体がある」4 つ目の位置を占め、しかも版を持つ | OQ-00041 の実質的な前進 |
| A2 | 発見性が案件リポの内容から独立する。skill は `description` の一致でロードされる（[EVID-00012](../evidence/00012-skills-are-progressive-disclosure.md)）が、現行はその skill が案件リポに置かれているかに依存する。プラグインなら user / workspace / team の単位で有効化でき、Claude Code は `.claude/settings.json` に書けばフォルダ信頼だけでチームに配れる（EVID-00037） | 「知らないから使われない」の緩和 |
| A3 | [ADR-00023](../adr/00023-pf-first-step-agent-callable-client.md) の「エージェント可呼び面」の配布器として形が合う。Agent Plugins v1 が運ぶのは skill と MCP サーバの 2 種だけで、これは「コマンド面を正準とし、必要なら同型アダプタ（MCP）を足す」という契約とほぼ同じ形をしている。kernel CLI を MCP として被せるなら（[OQ-00038](../ledger/open-questions.md)）、その配布形は自然にプラグインになる | 契約の意味体系を増やさない |
| A4 | 器がベンダー中立で、AIDD が既に使っている Agent Skills 形式をそのまま採る。ツールが増えるたびに `.xxx/skills` の鏡を足す現行方式（[ADR-00011](../adr/00011-cross-tool-agent-integration.md)）の逃げ道になりうる | 橋の本数を減らせる可能性 |
| A5 | 案件リポに kernel の痕跡を残さずに始められる。`.agents/` を増やす合意が取れない既存リポでも、[PB-00017](../playbook/00017-apply-kernel-to-project.md) の段階 A〜C（根拠と ADR の後追い）から入れる | 段階導入と相性 |

## 敵対レビュー（等級付き）

| # | 等級 | 指摘 | 再検証 |
| --- | --- | --- | --- |
| P0-1 | P0 | 器と中身が一致しない。プラグインが運ぶのは skill と MCP（クライアント固有形式で加えて規則・フック・コマンド・実行ファイル）であり、`evidence/` `adr/` `ledger/` `templates/` と 3 つの検査は部品として存在しない。AIDD の重心は後者にある（[EVID-00008](../evidence/00008-pr-as-quality-gate.md)） | **妥当**。EVID-00037。「考え方を配る」は規格上できない。配れるのは入口とツール接続だけ |
| P0-2 | P0 | 現行 skill はそのままではプラグインに入らない。18 件すべてが `../../../playbook/…` を指し、4 件は `.github/scripts/*.sh` の実行を指示する。Agent Plugins は plugin root の外へ解決するパスを拒否し、Claude Code はマーケットプレイス経由をキャッシュへコピーして使う | **妥当**。EVID-00037。B 案でも「kernel の位置を解決する手順」を skill 側に持たせない限り、入口だけが配られて正本に届かない |
| P0-3 | P0 | プラグイン化の圧力は必ず「SKILL.md を厚くする」方向に働く。参照が切れるなら手順を書き写せば自己完結する、という誘惑が構造的に生まれる。それは [ADR-00009](../adr/00009-skills-as-playbook-entrypoints.md) が禁じた二重管理そのもので、以後 playbook の改訂がプラグインの版に追随しなくなる | **妥当**。この構想の最大の危険。採るなら「skill に手順を書き写さない」を配布側の不変条件として先に固定する必要がある |
| P0-4 | P0 | C 案は正本を二重化する。版を切って配る以上、kernel の main とインストール済みの版は別の権威になる。Claude Code は作者が `version` を上げるまで更新を配らない。鮮度（90 日）と 3 つの検査は kernel リポの中でしか効かないので、古い版の手順が現場で動いていることを kernel 側から検知できない | **妥当**。[ADR-00004](../adr/00004-staleness-policy.md) / [ADR-00012](../adr/00012-review-attestations.md) の鮮度統治の外に手順が出る。さらに同梱した `.github/scripts/*` をキャッシュから案件リポに向けて実行する事故が起きうる |
| P1-1 | P1 | 環境依存になる。git checkout は `AGENTS.md` と `.agents/skills/` を必ず持ってくるが、プラグインは環境側の状態で、cloud agent・CI・新しい harness では未インストールになりうる。結果、案件は「プラグインがある前提の入口」と「無い場合の入口」を二重に維持する | **妥当**。[ADR-00016](../adr/00016-shrink-conflict-surface.md) の「面を減らす」と逆行する。ネットワーク制限のある harness ではインストール自体できない（PB-00021 が既に想定する状況） |
| P1-2 | P1 | 製品名とチャネルが kernel に入り込む。`.cursor-plugin/` `.claude-plugin/`、マーケットプレイスへの申請と手動レビュー、`@marketplace` 名前空間はいずれも製品固有である。[EVID-00029](../evidence/00029-keep-platform-contract-generic.md) と ADR-00023 §5 は製品名を kernel の契約にしないと決めた | **妥当**。オープン標準だけに絞れば汎用だが、標準も `skills/` を plugin root 直下に要求するため `.agents/skills/` を正本とする ADR-00011 と衝突し、3 つ目の鏡（symlink）と CI 検査が増える |
| P1-3 | P1 | 統治の迂回を配布物に埋め込める。Cursor Plugins と Claude Code plugins は hooks / commands / settings / bin を運べるため、「検査を通す」「日付を更新する」自動化を同梱する誘惑が生まれる。それは [ADR-00017](../adr/00017-machines-record-facts-humans-decide-status.md)（機械は status を遷移させない）と、鮮度検査を迂回するだけの更新を禁じた規範に直接触る | **妥当**。`graphify install`（規則・skill・フックの書き込み）を採らないと決めた判断（[PB-00024](../playbook/00024-choose-model-effort-context.md)）と同型の問題 |
| P1-4 | P1 | 順序が逆である。roadmap 2-2（配布方法を ADR で決める）は 1-4（spec リポでの試走）に依存している。試走 1 件も終わっていない段階で配布器を作ると、まだ形の定まらない手順を版付きで外に出し、以後は互換性の負債になる。[ADR-00019](../adr/00019-kernel-and-project-layers.md) §5 は初期化スクリプトを作らないと決め、「機械的な複製が必要になったら別途決める」と留保した。プラグインはその機械的な複製であり、必要性の観測（[OQ-00017](../ledger/open-questions.md)）は空のまま | **妥当**。着手条件を書かずに採ると、留保の意味が消える |
| P1-5 | P1 | 供給側のコストが増える。マニフェスト、マーケットプレイス登録と審査、版付け、クライアントごとの拡張ディレクトリ、2 つのエコシステムへの提出。kernel は文書リポで CI は 3 本、owner は 1 人である | **妥当**。手書きの表が腐る問題（[OQ-00019](../ledger/open-questions.md)）と同じ腐り方をする面が増える |
| P2-1 | P2 | 受け側に実行権限の信頼を要求する。プラグインは hooks / bin / MCP を運べるため、文書の知識ベースを配るために「このプラグインを信頼するか」の判断を相手に負わせることになる | **妥当**。価値（入口の発見性）と risk（実行可能物の信頼）の釣り合いが悪い。配るなら skill と MCP に限り、hooks / bin を入れないことを明示する |
| P2-2 | P2 | 18 skill の `description` が丸ごとチームの全ワークスペースに常時載る。kernel 保守用の skill（`aidd-rebuild-index` / `aidd-resolve-conflict` / `aidd-graph-review` など）は案件では使わない | **妥当**。Tier 0 / 1 の総量上限は [OQ-00004](../ledger/open-questions.md) で未決のまま（[EVID-00009](../evidence/00009-context-budget-is-finite.md)）。配布集合という新しい切り分け軸が必要になり、「1 skill = 1 playbook」以外の分類が増える |

## 既存決定との矛盾点検

| 対象 | 衝突するか | 内容 |
| --- | --- | --- |
| ADR-00009（skill は入口） | **条件付きで両立** | プラグイン内でも手順を書き写さなければ両立する。書き写した瞬間に違反（P0-3） |
| ADR-00011（正本 1・橋だけ） | **緊張** | 標準は `skills/` を plugin root 直下に要求する。正本を `.agents/skills/` に保つには 3 つ目の symlink 鏡と CI 検査が必要（P1-2） |
| ADR-00017（status は人間） | **危険** | hooks を同梱すると迂回路を配れる。配布物から hooks / bin を除けば衝突しない（P1-3） |
| ADR-00019 §5（初期化スクリプトを作らない） | **緊張** | プラグインは「機械的な複製」に当たる。留保を解くには必要性の観測が要る（P1-4） |
| ADR-00023 §5（kernel に PF 製品用 skill を増やさない） | **両立** | プラグインは配布器であり、実装は別リポ。kernel 側に増えるのは配布の決定だけ |
| PB-00021 手順 7（skill をコピーしない） | **両立し、むしろ改善** | プラグインは案件リポの作業ツリーに入らないため、CI 複製時の `aidd-playbook` 検査 ERROR という失敗様式を回避できる |
| EVID-00029（契約に製品名を焼かない） | **要注意** | オープン標準の語（プラグイン / skill / MCP）までは汎用。マーケットプレイス名や製品固有ディレクトリは契約に入れない |

## 採るなら満たすべき必要条件（B 案の設計制約）

1. skill に手順を書き写さない。手順の正本は kernel の `playbook/` のままとする（ADR-00009）
2. 各 skill は最初に kernel の位置を解決する手順を持つ。ワークスペース内の clone → MCP / URL の順で、見つからなければ「読めない」と報告して止まる
3. 配布物には hooks / bin / settings を入れない。運ぶのは skill と MCP サーバだけにする（ADR-00017 の迂回を配らない）
4. 配る skill は案件向けの部分集合に限る。kernel 保守用は配らない（EVID-00009 / OQ-00004）
5. プラグイン側の `skills/` は `.agents/skills/` への symlink とし、正本を 1 か所に保つ。対応関係は CI で検査する（ADR-00011 の既存規律の延長）
6. プラグインの `version` は kernel の tag と一致させ、どの kernel 状態を配ったかを追える形にする

## GRAPH レビュー信号（本レビュー時点）

| 種別 | 対象 | 扱い |
| --- | --- | --- |
| 未使用の根拠 | EVID-00037 | **意図的に残す**。この観測に乗る決定は OQ-00044 の判断待ちで、ADR はまだ書かない（ADR-00017）。事実部分のみ [CLAIM-00038](../ledger/claims.md) として錨を張り、草案依存を注記した |
| 手順のない決定 | ADR-00022 / ADR-00023 | 本レビューの範囲外。既存の扱いを変えない |
| 入口のない手順・追随していない決定 | 複数 | プラグイン系のクラスタ外。今回は触らない |

参照切れ・90 日 stale・ID 衝突は当該範囲で検出なし（`check-staleness.sh` / `build-index.sh --check` / `build-graph.py --check` / `check-id-collisions.sh` はいずれも PASSED）。

## 判定（要約）

「この考え方をプラグインとする」は、字義どおりには成立しない。プラグインが運べるのは skill と MCP サーバであり、AIDD の重心である evidence / ADR / ledger / 検査 / PR は運べない（EVID-00037）。したがって構想が意味を持つのは、「知識ベースの配布」ではなく **「入口とクライアント接続の配布」** と読み替えたとき、すなわち上の B 案に限られる。C 案（kernel 全体の同梱）は正本を二重化し、鮮度統治の外に手順を出すので採らない。

B 案も、今すぐ着手するのは早い。roadmap は配布方法の決定（2-2）を試走（1-4）に依存させており、その試走はまだ 1 件も終わっていない。手順の形が固まる前に版付きの器へ入れると、以後は互換性の負債として残る。いま安いのは、**プラグインを OQ-00041 の 4 つ目の選択肢として明示し、着手条件と設計制約を書き留めておくこと**である。それが本レビューの成果物であり、決定そのものは人間に残す（ADR-00017）。

## 人間への依頼

- [OQ-00044](../ledger/open-questions.md) を読み、(1) プラグインを配布路の選択肢に加えるか、(2) 範囲を B 案（案件向け skill の部分集合 + MCP アダプタ）に限るか、(3) 着手条件を「roadmap 1-4 の試走完了 + [OQ-00038](../ledger/open-questions.md) の決着」とするかを判断する
- [EVID-00037](../evidence/00037-plugin-formats-carry-skills-and-mcp-not-the-corpus.md) を読み、問題なければ `draft` → `active`。実機で 1 つ試したい場合は、Claude Code の `@skills-dir`（インストール不要・その場で読む経路）で本リポジトリを 1 回読ませるのが最小の検証になる
- 配布方法を決めるとき、ADR は本レビューの「必要条件」6 項目を条項として持つ形にすると、P0-3（skill が厚くなる）と P1-3（統治の迂回）を構造的に防げる

<!-- 以降は末尾にのみ追記すること。既存行の編集・削除は禁止。 -->
