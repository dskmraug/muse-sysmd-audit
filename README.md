# muse-sysmd-konmari

Muse の常駐ファイル（システムmdファイル: SOUL.md／IDENTITY.md／USER.md／AGENTS.md／MEMORY.md／TOOLS.md）を、整理→整頓→清掃→しつけの4段階で棚卸しするスキルです。Muse の6ファイル構成に特化しています。

- 正本スキル: `skills/muse-sysmd-konmari/SKILL.md`
- Claude Code: このフォルダはプラグインとして読み込めます（`.claude-plugin/plugin.json`）
- LLM向け索引: `llms.txt`
- 版: 0.3.0
- 公開先: https://github.com/dskmraug/muse-sysmd-konmari （名義: Daisuke Mori）

## できること

常駐ファイルの監査について、候補出しから承認後の実施・照合までの進め方を案内します。

- 監査対象6ファイル（SOUL／IDENTITY／USER／AGENTS／MEMORY／TOOLS）の棚卸し
- 最初に各箇条が「そもそも残すべき事実か」を判定する関門（第0観点: 残す／参照へ圧縮／削除候補）
- 4段階での点検（整理＝取捨選択、整頓＝置き場・正本・構造化、清掃＝冗長・古い事実・初期文の除去、しつけ＝発火点・one-in-one-out・見直し時期＝receipt）
- 候補は番号付きで出すだけにし、削除・書き換えは利用者の承認後に行う進め方
- 直したあと、失われた情報がないかの照合と報告

## できないこと

- 監査の場で削除・書き換えを即時に行うことはしません（候補出しまでが監査の範囲です）
- スキルの監査そのものは対象外です
- 文章の推敲は扱いません

## 入れ方

スキルフォルダへ置く形が基本です。

```bash
# 例: Claude Code のユーザースキル置き場へ
cp -r skills/muse-sysmd-konmari ~/.claude/skills/
```

Claude Code のプラグインとして試す場合:

```bash
claude --plugin-dir ./muse-sysmd-konmari
```

## 使い方

システムmdファイルの監査、棚卸し、常駐ファイルの点検を頼まれたときにスキルが発火します。定期のメモリ・md監査の回で、システムmd分を点検するときにも使います。監査は整理（取捨選択）から始め、残すと決めた箇条だけを整頓・清掃・しつけの順に点検します。

## English summary

A skill for auditing Muse's always-loaded system Markdown files (SOUL.md, IDENTITY.md, USER.md, AGENTS.md, MEMORY.md, TOOLS.md). It is specific to Muse's six-file layout.

The audit runs in four stages, in order:

1. **Triage** — Before anything else, each entry is judged on whether it is worth keeping at all: keep, compress into a reference to the canonical source, or remove. Entries that fail this gate are not polished or reorganized; they are proposed for removal.
2. **Place** — Each surviving entry gets one home file and one canonical source; everything else references it.
3. **Clean** — Redundancy, stale names and facts, and leftover template text are removed from what remains.
4. **Discipline** — The rules that keep the files from drifting again are checked: firing points, one-in-one-out budgets, and review receipts.

The audit only proposes numbered candidates, each carrying its triage verdict and stage. Edits happen after the user's approval, and results are verified against the original files. Auditing skills themselves and prose editing are out of scope.

Install: copy `skills/muse-sysmd-konmari/` into your skills folder, or load this folder as a Claude Code plugin (`.claude-plugin/plugin.json`). License: MIT.

## 構成

```
.claude-plugin/   Claude Code プラグインのマニフェスト
skills/           正本スキル（SKILL.md + skill.yaml）
README.md         このファイル
CHANGELOG.md      版の履歴（自家用版との差分もここに記録）
NOTICE            帰属と変更の明示
llms.txt          LLM向け索引
LICENSE           MIT License
```

## サポート

Issue は歓迎します。不具合や分かりにくい点があれば、修正・更新で対応します（対応時期はお約束しません）。

## ライセンス

MIT License（`LICENSE` を参照）。観点の一部は agent-instructions（MIT、Pawel Huryn）の要約を含みます。帰属の詳細は `NOTICE` を参照してください。
