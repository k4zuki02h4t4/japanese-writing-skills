---
name: japanese-writing
description: 日本語の文章を書く・直すときの入口スキル。全ての執筆・校正に共通する原則（初心者・高校生レベルで文系・理系問わず分かる、難しい単語や言い回しを使わない、Aを称賛するためにBを蹴落とさない）を定め、必須の規範スキル群と校正用MCP（lycorp_ja_text_analysis）への振り分けを行う。記事、解説文、noteの有料記事、技術文書など、日本語の文章を生成・推敲するときに使用する。noteの有料記事には追加の構成ルールが条件付きで加わる。
---

# japanese-writing

日本語の執筆・校正の入口。原則そのものはこのファイルには書かず、正は `references/` に置く。このファイルは、読む順番と振り分けだけを定める。

## 作業の流れ

1. **設定の確認（初回と、校正用MCPが使えないときだけ）**
   `setup/mcp-setup.md` の手順で、設定ファイルの優先順位に従って `<Client ID>` を探す。どちらの設定ファイルを使ったかは、必ず使用者に分かる形で伝える。未設定なら、勝手に進めず設定の作成を案内する。

2. **必須の規範を読む**
   `references/required-skills.md` の一覧と順番に従って、規範スキル群を読む。`cognitive-rhythm-writing` と `japanese-tech-writing` は、このスキルの隣（`../cognitive-rhythm-writing/SKILL.md` など）にあればそちらを正とし、なければ配布元のURLから読む。

3. **共通原則を適用する**
   `references/core-principles.md` を読む。これは全ての執筆・校正で常時適用する。条件によって外れることはない。

4. **追加項目を判定する**
   note.comで販売する有料記事のときだけ、`references/note-paid-article.md` を追加で読む。それ以外の文章には適用しない。

5. **執筆する**
   原則と規範に従って書く。規範同士がぶつかる場合は、共通原則（読み手が分かること）を優先する。

6. **校正する**
   次の順で機械的な点検を通す。
   - `lycorp_ja_text_analysis`（MCP）で日本語の解析・校正にかける
   - `natural-japanese` の観点で、AIらしい書き癖と不自然な日本語を直す
   - `textlint`（textlint-rule-preset-ai-writing）が使える環境では実行する
   - `cognitive-rhythm-writing` の執筆後の点検手順で、リズムと駄文を点検する

7. **最終確認**
   `references/core-principles.md` の確認項目と、適用した追加項目の確認項目に照らして読み返す。直した箇所も含め、元にない内容を足していないかを確認する。

## ファイル構成

- `references/core-principles.md` — 全ての執筆・校正で共通の原則（正）
- `references/note-paid-article.md` — note有料記事のときだけの追加項目（正）
- `references/required-skills.md` — 必須スキル・ツールの一覧と役割（正）
- `setup/mcp-setup.md` — 校正用MCPの接続手順。環境固有の話はここに隔離する
- `templates/` — 各ツールの設定テンプレートと、設定ファイルの見本。`<Client ID>` はプレースホルダのまま置き、実値は書かない
