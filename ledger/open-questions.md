---
id: LEDGER-OQ
title: Open questions
status: active
last_reviewed: 2026-08-25
owners:
  - TeramachiShunsuke
tags:
  - ledger
  - open-questions
---

# Open questions

未決のみを置く。解決したら changelog に一行残して削除するか、末尾の Resolved へ移す。

## Open

- OQ-00001: 90 日の鮮度窓をドメイン別に短縮する必要があるか？（初期は一律 90）
- OQ-00002: frozen → deprecated 遷移を CI 例外としてどう安全に扱うか？（現状は owners 承認の明示 PR）
- OQ-00004: Tier 0 / Tier 1 の総量に上限（行数またはトークン）を設けるか？（現状は上限なし。増やすときは ADR で合意）
- OQ-00005: 生成物 `INDEX.md` をリポジトリに置き続けるか、CI 生成に切り替えるか？（現状は差分レビュー可能性を優先して commit する）
- OQ-00007: SDD の「昇格するか」の判断を機械支援できるか？（現状は PB-00008 の質問リストによる人間判断）
- OQ-00009: 意味グラフ（Graphify 等）を定期的に回して探索する運用を作るか？（現状は任意のローカル探索のみ。ADR-00010）
- OQ-00010: 構造グラフを `graph.json` としても出力し、外部ツール（Neo4j / Gephi / Obsidian）に渡せるようにするか？
- OQ-00011: Windows で `core.symlinks` が無効な checkout では `.claude/skills/` の鏡がテキストファイルになる。Claude Code 側の `/import` に任せるか、複製へ切り替えるか？（現状は symlink 前提。adr:ADR-00011）
- OQ-00012: Codex / Claude Code での実動作を CI か手順で検証する手段を持つか？（Codex / Claude Code とも実機での skill 発火を 2026-08-09 に確認済み。REV-00005。CI 化の手段は未決。evidence:EVID-00015）
- OQ-00014: staleness / index の検査を fixture テスト付きの単一検証器へ統合するか？ ADR-00012 で schedule 実行・未来日拒否・macOS 動作は解消した。**残りは status 列挙・ID とファイル名の整合・base 欠落時の失敗（現状は警告してスキップ）・回帰を守る fixture テスト**（evidence:EVID-00016）
- OQ-00015: evidence の証拠能力を区別するメタデータ（source type / observed_at / confidence / 支持と反証の別）を導入するか？（現状の参照グラフは参照の存在のみを検査し、支持・反証・単なる関連を区別しない。adr:ADR-00010）
- OQ-00017: AIDD の効果（関連文書検索の成功率・手戻り・レビュー時間・グラフ警告の有効率）を実プロジェクトで測定するか？（測定なしに知識表現を増やすと文書官僚制化する懸念。REV-00005）
- OQ-00018: 期限日の集中をどう散らすか？ 全文書の `last_reviewed` が 2026-08-08/09 に集中しており、期限も 2 日に集中する。週次 `schedule` の下では、その週に main が 40 件超のエラーで赤くなる（証跡を計画的に分散する運用で緩和できるが、仕組みはない。adr:ADR-00012 REV-00006）
- OQ-00019: 規範文書に散らばる手書きの表（Tier 表が README / CONVENTIONS / GUIDE、ツール対応表が AGENTS / README / GUIDE）を単一の出所にするか？ 生成インデックスと同じ腐り方をする（evidence:EVID-00010 REV-00006）
- OQ-00020: frozen 文書は根拠節と `related` の突き合わせから外れる。ADR-00002 のズレ（EVID-00003）をどう解消するか？（後継 ADR を作るか、frozen を解くか。adr:ADR-00013）
- OQ-00022: 受け入れ例の粒度と網羅の目安をどう決めるか？（例が多すぎるとテストが遅く、少ないと解釈が入る。adr:ADR-00014）
- OQ-00023: 意味グラフの提案を `related` へ焼き込む作業を、誰がどの頻度で回すか？（現状は運用未定。adr:ADR-00013）
- OQ-00024: 台帳を towncrier 方式の断片ファイルへ分割するか？ 現状は `merge=union` で行競合を消しているが、重複 ID は残りうる。分割すると 1 ファイル grep の利点が消える（evidence:EVID-00021 adr:ADR-00016）
- OQ-00025: レビュー判定を日付から Doorstop 方式の指紋（内容ハッシュ）へ移すか？ 本文を変えずに日付だけ進める操作を機械的に検出できるようになるが、`frozen` 文書は指紋を本体に書けないため証跡側に持つ設計が要る（evidence:EVID-00022 adr:ADR-00017）
- OQ-00026: 未着地の PR 同士の ID 衝突を、機械的に決着させる規約を置くか？（PR 番号の大小で譲る側を決めれば error に昇格できるが、GitHub API への依存が入り、オフラインで走る現在の検査の性質が変わる。evidence:EVID-00023 adr:ADR-00018）
- OQ-00027: 並行度が上がっても連番を維持できるか？ 現在は「1 PR ずつ・main を base」で衝突窓を短く保っているだけで、同時に 5 本以上開く運用は試していない。破綻したら採番方式そのもの（スラッグ / 外部番号）を選び直す必要があり、`frozen` 文書の扱いが論点になる（evidence:EVID-00023 adr:ADR-00003 ADR-00018）
- OQ-00028: UI デザイン成果物（Figma・Design System・画面状態）の正本と KB / 案件 ADR の境界を、専用 ADR として固定するか？（現状は ADR-00014 の契約・決定・振る舞い分解を UI に当てた適用指針のみ。playbook:PB-00016）
- OQ-00029: 散在ソース（Slack / Google Meet / Confluence）の取得を MCP や API 連携にするか、人間が本文を渡す貼り付け運用に留めるか？（現状は PB-00018 が貼り付け前提。コネクタは PF 側。認証情報は git に置かない。evidence:EVID-00025 EVID-00027 EVID-00028 adr:ADR-00020 REV-00007）
- OQ-00032: アカウント由来の原文を、個人下書き・案件 KB・kernel のどの層まで昇格してよいか？（ADR-00020 は kernel 直書きを禁じた。案件層の扱いと、削除・権限剥奪の伝播は未決。evidence:EVID-00027 adr:ADR-00020 REV-00007）
- OQ-00033: 実行ワークフロー（担当・待ち・ACL ゲート）の状態をどこに置くか？ PF 側の状態機械、GitHub Issue/PR、書かない、のどれか。playbook に状態を持たせる案は ADR-00020 が今は採らない。案件リポ側は ADR-00025 が Jira を進行状態の既定に置いた。kernel / PF 側は未決（evidence:EVID-00008 adr:ADR-00017 ADR-00020 ADR-00025 REV-00007）
- OQ-00034: PF が git に PR を出すときの GitHub 主体は何か？ IdP ユーザーに紐づく GitHub App の代行か、共通サービスアカウントか。認証情報は git に置かない前提で決める。特定 IdP 名には固定しない（evidence:EVID-00028 EVID-00029 adr:ADR-00020 REV-00007）
- OQ-00038: エージェント可呼び面の配布は、CLI を先に配って MCP を後から薄く被せるか、最初から CLI+MCP を同梱するか？（契約の意味体系は同一。adr:ADR-00023 evidence:EVID-00031）
- OQ-00040: 受け入れ条件のブラッシュアップで既定にした「3 巡・観点 6 つ・等級 3 段」は妥当か？ 実案件で巡回数・残った P0/P1・PdO の回答所要を測って見直す（現状は経験則。evidence:EVID-00032 adr:ADR-00024、粒度は OQ-00022、効果測定は OQ-00017 と同根）
- OQ-00041: kernel の skill を案件（spec）リポのエージェントへどう届けるか？ AGENTS.md から kernel URL を参照するだけか、SKILL.md をコピーしてリンクを URL に書き換えるか、submodule か。コピーは手順の二重管理ではないが skill 本文のドリフトは起きうる（現状は PB-00021 手順 7 が URL 参照のみ、コピー禁止としている。4 つ目の案「プラグインとして配る」は OQ-00044。adr:ADR-00009 ADR-00011 ADR-00019 ADR-00024）
- OQ-00043: モデル階層（S / M / L）× effort の既定表と昇格規則は妥当か？ PR 本文「モデル」節の 5 項目（種別・初回階層 / effort・自動検査の初回合否・再試行回数・最終階層）を案件で集計し、初回合格率と昇格回数で見直す（現状は経験則と 1 : 2 : 5 の価格比。evidence:EVID-00035 adr:ADR-00027、ロードマップ 2-3）
- OQ-00044: kernel をプラグイン（オープン標準の Agent Plugins、または Cursor / Claude Code の固有形式）として配る選択肢を採るか？ 採るなら範囲を「案件向け skill の部分集合 + kernel を読む MCP アダプタ」に限り、kernel 全体（playbook / templates / CI スクリプト）の同梱は採らないか。着手条件を roadmap 1-4 の試走完了と OQ-00038 の決着に置くか。採るときの設計制約（skill に手順を書き写さない、hooks / bin を配らない、`skills/` は正本への symlink、version は kernel の tag に一致）を ADR の条項にするか（プラグインが運べるのは skill と MCP だけで、evidence / ADR / ledger / 検査は運べない。現行 skill は 18 件すべてが plugin root の外を参照する。evidence:EVID-00037 adr:ADR-00009 ADR-00011 ADR-00019 ADR-00023 REV-00011、OQ-00041 の 4 つ目の案、ロードマップ 2-2）

## Resolved

- OQ-00042: 人間が EVID-00032..00036 / ADR-00024..00027 / PB-00020..00024 を `draft` → `active` にするか？ → **する**（運用者指示 2026-08-20）。続けて ADR-00014 §3 に PB-00020 参照を戻し、AGENTS / README / GUIDE / PB-00013 / PB-00016 / ADR-00010 の `draft` 表記と CLAIM-00034..00037 の草案依存注記を外した（adr:ADR-00017 ADR-00024 REV-00010、2026-08-20）
- OQ-00039: 人間が EVID-00031 と ADR-00023 を `draft` → `active` にするか？ → **する**（運用者指示 2026-08-15）。続けて AGENTS / README / GUIDE の PF 一文を ADR-00023 に揃えた（adr:ADR-00017 ADR-00023 evidence:EVID-00031 REV-00009、2026-08-15）
- OQ-00037: 複数 surface の前に共有クライアント契約を先に固定するか？ → **する**。契約内容とクライアント第一歩の範囲は ADR-00023（`active`）。実装は別リポ（adr:ADR-00023 evidence:EVID-00031 EVID-00029 REV-00009、2026-08-14/15）
- OQ-00036: 第一世代で VS Code 系と IntelliJ を同時に出すか？ → **同時には出さない**。IDE 拡張自体をクライアント第一歩にしない（adr:ADR-00023 REV-00008 REV-00009、2026-08-14/15）
- OQ-00035: PF の第一世代 surface は何か？ → **コマンドラインを正準とし、必要なら同型アダプタ（例: MCP）**。Web / IDE / desktop はクライアント第一歩の外（adr:ADR-00023 evidence:EVID-00031 REV-00008 REV-00009、2026-08-14/15）
- OQ-00031: 文書の認可をどこに置くか？ → **git の外**。認証は IdP（今の利用は Okta）、認可とソース ACL の加味は PF。git は認証情報を使わず、Frontmatter に ACL を足さない（adr:ADR-00020 evidence:EVID-00026 EVID-00028 EVID-00029、2026-08-13）
- OQ-00030: 主体（principal）は何か？ → **git の外の IdP**。今の利用は Okta。GitHub アカウントでも git の committer でもない。IdP 製品名は kernel の契約にしない（adr:ADR-00020 evidence:EVID-00028 EVID-00029、2026-08-13）
- OQ-00021: 案件限りの ADR を spec / 実装リポジトリのどこに、どの体裁で置くか？ → **案件リポ側**。kernel の `adr/` には入れない。案件リポ内のディレクトリ名は案件が決める（adr:ADR-00019 evidence:EVID-00024、2026-08-13）
- OQ-00016: 他プロジェクトへコピーして使う初期化手段（core / project の二層分離）を作るか？ → **二層分離は採用する**。本リポジトリは働き方の kernel、案件の考え方は案件リポ。参照は URL。owner・日付・ライセンスを書き換える初期化スクリプトは作らない（adr:ADR-00019 evidence:EVID-00024、2026-08-13）
- OQ-00008: `GRAPH.md` の警告をいつ CI エラーへ昇格させるか？ → **違反 0 件・修正方法が一意・frozen を壊さない、の 3 条件**を満たしたとき。基準と等級表は ADR-00013、手順は PB-00011（adr:ADR-00013 evidence:EVID-00017、2026-08-09）
- OQ-00003: claims 錨のリンク切れを自動検知するか？ → **する**。`build-graph.py` が錨・`related`・文書間リンクの解決を検査し、CI を落とす（adr:ADR-00010 evidence:EVID-00014、2026-08-09）
- OQ-00006: skills を `.cursor/skills/` 以外へ複製するか？ → **複製しない**。正本を `.agents/skills/`（Codex / Cursor が読む）に置き、Claude Code 用に `.claude/skills/<name>` の symlink だけを作る。対応関係は CI が検査する（adr:ADR-00011 evidence:EVID-00015、2026-08-09）
- OQ-00013: frozen・90 日鮮度・reviews 追記のライフサイクル矛盾をどう解消するか？ → **レビュー証跡を分離する**。`ledger/attestations.md` への追記で実効レビュー日を導出し、frozen は本文を触らずにレビューできる。reviews と証跡台帳は追記専用ログとして期限・日付同期の対象外にした（adr:ADR-00012 evidence:EVID-00016、2026-08-09）
