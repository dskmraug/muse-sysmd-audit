# Changelog

## 版の付け方

- パッチ（例: 0.3.0 → 0.3.1）: 進め方が変わらない直し。誤字、READMEや説明文の手直し、リンクの修正など
- マイナー（例: 0.3.0 → 0.4.0）: 進め方や位置づけが変わる変更。観点・段階の追加や組み直し、改名、前提の変更など
- メジャー（例: 0.x → 1.0.0）: 対象や前提が根本から変わり、前の版の手順がそのまま使えなくなるとき

## 0.5.0 — 2026-12-28

- 枠組みを4段階から5段階へ直した。もとの型である5S（整理・整頓・清掃・清潔・しつけ）の「清潔」を落としていたため
  - 段階4 清潔（新設）: 観点8（入口のルーティング化）・観点10（one-in-one-out）・観点11（記憶頼み規則の移行）。きれいな状態を保つ仕組みをここで点検する
  - 段階5 しつけ: 観点9（発火点）・観点12（見直し時期＝receipt）
  - 段階2 整頓からは観点8が段階4へ移った。観点の番号そのものは変えていない

## 0.4.0 — 2026-12-28

- 前提を Muse にそろえた。「Muse 特化」と言いながら入れ方と書き振りが Claude Code 前提だった食い違いの解消
  - 入れ方: Muse のカスタムスキル置き場（`~/workspace/custom-skills/`）へスキルフォルダをコピーする形に変更
  - Claude Code プラグインのマニフェスト（`.claude-plugin/plugin.json` と `marketplace.json`）を削除した
  - README と llms.txt の説明から Claude Code 前提の案内を外し、llms.txt の要約も第0観点と4段階に合わせて更新した

## 0.3.0 — 2026-12-28

- スキル名を変更した: `muse-sysmd-audit` → `muse-sysmd-konmari`（GitHub リポジトリ名、skills/ 配下のフォルダ名、frontmatter の name、skill.yaml、マニフェスト、README、llms.txt、NOTICE をそろえた。ローカルのパッケージフォルダ名も `lily-muse-sysmd-konmari` へ変更。自家用版のスキル名は `lily-muse-sysmd-konwari` とした）
- 監査の進め方を4段階の枠組み（整理→整頓→清掃→しつけ）に組み直した。観点の番号（第0観点と1〜12）は保ったまま段階の下へ振り分け、各段階に「終わりの判定」を置いた。前の段階が終わっていない箇条は次へ進めない
- 「進め方」も段階の順に書き直し、候補には存続判定に加えて「どの段階の候補か」の併記を必須とした

## 0.2.0 — 2026-12-28

- 第0観点「残すべき事実か」を新設。観点1〜12に入る前に、箇条ごとに存続判定（残す／参照へ圧縮／削除候補）を根拠1行つきで付け、不要寄りの箇条は置き場・構造の点検へ進めない形にした
- 「進め方」を改め、第0観点を第1手順として固定した。あわせて、候補には存続判定の併記を必須とし、併記がない候補は未完成として扱うことを明記した
- 説明文（SKILL.md の description と skill.yaml）の冒頭に、最初に取捨選択を行う旨を加えた
- 自家用版との差分は 0.1.0 の項の形を保つ。自家用版で運用節に入っている「候補出しを外部へ渡すときの受け渡し条件」は、利用者環境固有のため今回も取り込んでいない

## 0.1.0 — 2026-12-26

- 初版の配布形。Muse 特化の形で作成。正本スキル `skills/muse-sysmd-audit/SKILL.md` と `skill.yaml` を同梱。
- Claude Code プラグインのマニフェスト（`.claude-plugin/`）を追加。名義（author／owner）は Daisuke Mori。
- README、NOTICE、llms.txt、MIT License を追加。

### 公開用の整え

初回公開（GitHub `dskmraug/muse-sysmd-audit`、public）に向けて、版 0.1.0 のまま次の4点を整えた。

1. 公開名: `lily-muse-sysmd-audit` → `muse-sysmd-audit`（公開名から `lily-` の接頭辞を外す決まりによる。skills/ 配下のフォルダ名、frontmatter の name、skill.yaml、マニフェスト、README、llms.txt、NOTICE をそろえた。ローカルのパッケージフォルダ名は `lily-muse-sysmd-audit` のまま）
2. 名義: plugin.json の author と marketplace.json の owner に Daisuke Mori を記入（当初は未記入だった）
3. サポート方針: README のサポート節を「Issue は歓迎します。不具合や分かりにくい点があれば、修正・更新で対応します（対応時期はお約束しません）」に変更（当初のベストエフォート表記から変更）
4. 公開先: README に GitHub リポジトリ `dskmraug/muse-sysmd-audit`（public）を記載

### 自家用版との差分

自家用版は `lily-system-md-audit`。監査対象6ファイルと観点1の置き場の対応、観点12件、構造化の決まり、進め方（候補出しだけ・実施は承認後・照合して報告）は同一に保った。差分は次のとおり。

1. スキル名: `lily-system-md-audit` → `lily-muse-sysmd-audit`（Muse 特化を名前に明示。frontmatter の name と skill.yaml をそろえた）
2. 説明文: うち固有の発火場面（週1回のメモリ・md監査、利用者が手動で頼む場面の名指し）と、他スキル名（lily-skill-health-watch等）への言及を除去し、「Muse の常駐ファイル」の監査であることを明示
3. 冒頭: 構造上の位置を示す引用行（リリィ専用層、利用者環境のパスを含む）を削除
4. 冒頭の導入文: 「エージェントの常駐指示ファイル」→「Muse の常駐指示ファイル」（特化先の明示）
5. 観点の出典: 「監査#101」の内部監査記録への参照と日付を除去し、agent-instructions（MIT、Pawel Huryn）への帰属だけを保持
6. 「うちでの運用」節を丸ごと削除（報告先、候補出しの担い手、サイズ上限80,000B、muse-doctor の相乗り、判定日は利用者環境固有のため）
7. 「境界」節: 他スキル名（lily-skill-intake-audit／lily-skill-health-watch／lily-skill-config-ledger）への言及を「スキルの監査そのものは対象外」という一般の書き方へ変更
8. 「境界」節: 「観点や手順の正本はこのスキルとし、AGENTS.md には発火文だけを残す」の1項を削除（利用者環境側の配線の都合のため）
