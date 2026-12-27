# muse-sysmd-konmari

Muse の常駐ファイル（システムmdファイル: SOUL.md／IDENTITY.md／USER.md／AGENTS.md／MEMORY.md／TOOLS.md）を、置き場・重複・冗長・鮮度の観点で棚卸しするスキルです。Muse の6ファイル構成に特化しています。

- 正本スキル: `skills/muse-sysmd-konmari/SKILL.md`
- Claude Code: このフォルダはプラグインとして読み込めます（`.claude-plugin/plugin.json`）
- LLM向け索引: `llms.txt`
- 版: 0.3.0
- 公開先: https://github.com/dskmraug/muse-sysmd-konmari （名義: Daisuke Mori）

## できること

常駐ファイルの監査について、候補出しから承認後の実施・照合までの進め方を案内します。

- 監査対象6ファイル（SOUL／IDENTITY／USER／AGENTS／MEMORY／TOOLS）の棚卸し
- 観点12件での点検（置き場の正しさ、正本の一元化、冗長、古い名前・古い事実、空欄・初期文、構造化、入口ファイルのルーティング化、発火点、one-in-one-out、記憶頼み規則の移行可否、見直し時期＝receipt）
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

システムmdファイルの監査、棚卸し、常駐ファイルの点検を頼まれたときにスキルが発火します。定期のメモリ・md監査の回で、システムmd分を点検するときにも使います。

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
