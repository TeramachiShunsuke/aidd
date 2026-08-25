---
id: EVID-00037
title: プラグイン規格が運べるのは skill と MCP であり、KB 本体と検査は運べない
status: draft
last_reviewed: 2026-08-25
owners:
  - TeramachiShunsuke
tags:
  - plugins
  - skills
  - agents
  - portability
  - delivery
related:
  - EVID-00015
  - EVID-00012
  - EVID-00008
  - ADR-00009
  - ADR-00011
---

## 主張

2026-08 時点のプラグイン規格（Agent Plugins 1.0.0、Cursor Plugins、Claude Code plugins）が運べる部品は **skill と MCP サーバ**（クライアント固有形式では加えて規則・フック・コマンド・実行ファイル）であり、`evidence/` `adr/` `ledger/` `templates/` と 3 つの検査という AIDD の本体は部品として定義されていない。さらにオープン標準は plugin root の外へ出るパスを拒否し、Claude Code はマーケットプレイス由来のプラグインをキャッシュへコピーして使う。本リポジトリの skill は 18 件すべてが `../../../` で repo 直上を参照するため、そのままプラグインに入れても手順の正本へ到達できない。

## 観測

各公式文書は 2026-08-25 に参照した。

### Agent Plugins 1.0.0（オープン標準）

- [Agent Plugins](https://agent-plugins.org/) は「an open, vendor-neutral standard for packaging reusable components into portable plugins」であり、対象は [Agent Skills](https://agentskills.io/specification) と [MCP サーバ](https://modelcontextprotocol.io/specification) の 2 種類。[仕様](https://agent-plugins.org/specification) §6 は「Agent Plugins v1 defines exactly two component types: **skills** and **MCP servers**. Other component types are outside the v1 format and do not affect conformance.」と述べる。
- 構造は固定である。`plugin.json` が plugin root に必須で、スキーマは閉じている（`$schema` / `name` / `version` / `description` / `author` / `homepage` / `repository` / `license` / `keywords` / `extensions` のみ）。skill は `skills/` の**直下の子ディレクトリ**だけを走査し（「Clients MUST NOT recursively search deeper descendants」）、MCP は plugin root の `mcp.json` だけから読む。`plugin.json` で置き場所を差し替えることも、部品をインラインで宣言することもできない。
- パスの封じ込めが規範である。§3 は「the filesystem-resolved path MUST remain within the filesystem-resolved plugin root. Symlinks, junctions, reparse points, and equivalent filesystem mechanisms MAY resolve to targets within the plugin root, but clients MUST reject package paths that resolve outside it.」と定める。plugin root 内に解決される symlink は許されるが、root の外は拒否される。
- 配布は規格の外にある。[Vercel の発表](https://vercel.com/blog/introducing-agent-plugins)は「The format is intentionally small and easy to implement, and it leaves installation, distribution, policy, user experience, and client-specific capabilities to each client.」と書く。クライアント固有の追加は `extensions` の逆ドメイン名前空間と、同名のトップレベルディレクトリに閉じる（仕様 §8）。
- 版は `version` 文字列で、クライアントが更新判定とキャッシュ鮮度に使ってよい（仕様 §10.2「Clients MAY use `version` to determine whether updates are available and whether caches are stale.」）。
- 策定は Amazon / Cursor / Microsoft / OpenAI / Vercel の Core Maintainer による TSC で、[Google も Core Maintainer として参加した](https://developers.googleblog.com/en/agent-plugins-package-your-skills-tools-and-more/)。

### Cursor（2 形式を併存）

- [Cursor: Plugins](https://cursor.com/docs/plugins) は Agent Plugins（root の `plugin.json`、skill と MCP）と Cursor Plugins（`.cursor-plugin/plugin.json`、加えて rules / agents / commands / hooks / variables）の 2 形式を挙げる。プラグインは git リポジトリとして配布し、[reference](https://cursor.com/docs/reference/plugins) は 1 リポジトリに複数プラグインを置く `.cursor-plugin/marketplace.json` を定義する。
- 公式マーケットプレイスへの掲載は申請と手動レビューを通る（「Plugins are distributed as Git repositories and submitted through the Cursor team」「Every plugin is manually reviewed before it's listed」）。インストールと有効範囲（user / workspace / team）は Customize から管理し、チーム共有のマーケットプレイスも持てる。
- `hooks/hooks.json` は agent / Tab / workspace のライフサイクルで走るスクリプトを定義できる。

### Claude Code（独自形式）

- [plugins reference](https://code.claude.com/docs/en/plugins-reference) は plugin root の `.claude-plugin/plugin.json`（省略可・自動探索）と、`skills/` `agents/` `hooks/` `commands/` `.mcp.json` `bin/` `settings.json` などの部品位置を定義する。
- インストールは複製である。「For security and verification purposes, Claude Code copies *marketplace* plugins to the user's local **plugin cache** (`~/.claude/plugins/cache`) rather than using them in place」。`${CLAUDE_PLUGIN_ROOT}` は更新で変わり、旧版のディレクトリは一時的に残るだけで「treat it as ephemeral and don't write state there」とされる。
- 版は作者が上げるまで届かない。`version` を設定すると「users only receive updates when you bump it」。
- インストール手順を踏まない経路もある。skills ディレクトリ配下に `.claude-plugin/plugin.json` を置いたフォルダは `@skills-dir` として**その場で**読まれる（「the plugin is discovered in place rather than copied into the plugin cache」）。ただしプロジェクト範囲では Claude Code を起動したディレクトリの `.claude/skills/` だけを見て、リポジトリ直上へは遡らない。
- リポジトリ側からの宣言もできる。[plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces) は `.claude/settings.json` にマーケットプレイスを書けば、チームがフォルダを信頼した時点で追加のプロンプトなしに登録されると述べる。管理設定側には `blockedMarketplaces` や `strictKnownMarketplaces` による制限もある。

### Agent Skills 仕様（プラグイン内の skill が従う先）

- [Agent Skills specification](https://agentskills.io/specification) の Frontmatter は `name`（親ディレクトリ名と一致）・`description` を必須、`license` / `compatibility` / `metadata`（文字列から文字列への写像）/ `allowed-tools` を任意とする。本リポジトリの `metadata.aidd-playbook` / `metadata.aidd-tier` はこの範囲に収まる。
- ファイル参照は skill 内に閉じることが前提である。「When referencing other files in your skill, use relative paths from the skill root」「Keep file references one level deep from `SKILL.md`. Avoid deeply nested reference chains.」

### 本リポジトリの skill の実態（再現可能）

```bash
ls -1 .agents/skills | wc -l                      # 18
rg -c '\.\./\.\./\.\./' .agents/skills/*/SKILL.md # 18 ファイルすべてに一致
rg -l '\.github/scripts' .agents/skills/*/SKILL.md | wc -l # 4
```

- 18 件の skill はすべて `../../../AGENTS.md` `../../../CONVENTIONS.md` `../../../playbook/NNNNN-*.md` のように skill root の 3 つ上を指す。これは [ADR-00009](../adr/00009-skills-as-playbook-entrypoints.md) の「skill は入口、手順の正本は playbook」を素直に実装した結果である。
- 4 件は `bash .github/scripts/build-index.sh` のようにリポジトリのスクリプト実行を指示する。
- したがって、これらの skill が意味を持つのは kernel リポジトリの checkout の中だけであり、plugin root 配下へ切り出すと参照先が root の外に出る（Agent Plugins §3 の封じ込め要件に反する）か、キャッシュへコピーされた時点で存在しない。

## 限界

- 実機検証はしていない。本リポジトリを Agent Plugins / Cursor Plugins / Claude Code plugin として実際に読み込ませ、どこで失敗するかを確かめた記録はない。上記は規格・公式文書の記述と、本リポジトリに対する grep の結果である。
- 対応クライアントの一覧は、`agent-plugins.org` の Compatible Clients ページを機械可読な形で取得できなかったため、ベンダー発表（Vercel / Google）と検索結果に依存する。2026-08 時点で Codex / ChatGPT・Cursor・GitHub Copilot・VS Code・Kiro が挙がるが、部品種別と MCP トランスポートの対応差は未確認である。
- 「インストールはコピー」は Claude Code のマーケットプレイス経路についての記述である。Cursor のインストール実体（コピーかリンクか）と、Agent Plugins クライアント一般の実装は文書から確認していない。
- 企業ポリシー（許可マーケットプレイスの制限、信頼ダイアログの実運用）と、プラグイン経由で配った skill の発火率は測っていない。効果測定は [OQ-00017](../ledger/open-questions.md) と同じく空である。

## 関連

- [ADR-00009](../adr/00009-skills-as-playbook-entrypoints.md)
- [ADR-00011](../adr/00011-cross-tool-agent-integration.md)
- [EVID-00015](00015-agent-tools-read-different-paths.md)
- [EVID-00012](00012-skills-are-progressive-disclosure.md)
- [EVID-00008](00008-pr-as-quality-gate.md)
- [REV-00011](../reviews/00011-kernel-as-plugin-adversarial-review.md)
- [OQ-00041](../ledger/open-questions.md) / [OQ-00044](../ledger/open-questions.md)
