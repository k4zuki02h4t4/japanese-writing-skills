# 必須スキル・ツール

執筆・校正で使う必須のスキルとツールの一覧と、役割分担。正はこのファイルとする。

## 一覧

- [lycorp_ja_text_analysis](https://developer.yahoo.co.jp/webapi/jlp/mcp-guide.html)
  Yahoo! JLP の日本語テキスト解析 MCP。校正の機械的な点検に使う。接続手順は `../setup/mcp-setup.md`。
- [cognitive-rhythm-writing](https://gist.github.com/k16shikano/eb2929f13ed19c97188393d297be8432)
  説明文のリズムと緩急の規範。隣の `../cognitive-rhythm-writing/SKILL.md` があればそちらを正とする。
- [japanese-tech-writing](https://gist.github.com/k16shikano/fd287c3133457c4fd8f5601d34aa817d)
  日本語の文章規範。`cognitive-rhythm-writing` から読み込まれる。隣の `../japanese-tech-writing/SKILL.md` があればそちらを正とする。
- [natural-japanese](https://github.com/coji/natural-japanese)
  自然な日本語に直すためのスキル。AI らしい書き癖と不自然な表現の点検に使う。
- [textlint-rule-preset-ja-technical-writing](https://github.com/textlint-ja/textlint-rule-preset-ja-technical-writing)
  スキルではなく textlint のプリセット。使える環境では校正の機械チェックとして実行する。
- [textlint-rule-preset-ai-writing](https://github.com/textlint-ja/textlint-rule-preset-ai-writing)
  スキルではなく textlint のプリセット。使える環境では校正の機械チェックとして実行する。

## textlint コマンドを見つけられない場合

以下のコマンドでインストールを試みる

```bash
npm install --save-dev textlint textlint-rule-preset-ai-writing textlint-rule-preset-ja-technical-writing
```

## .textlintrc.json の指定

```json
{
    "rules": {
        "preset-ja-technical-writing": {
            "ja-no-mixed-period": {
                "allowPeriodMarks": [":"]
            },
            "no-exclamation-question-mark": {
                "allowHalfWidthExclamation": true
            }
        },
        "@textlint-ja/preset-ai-writing": true
    }
}
```

## 読む順番

1. `cognitive-rhythm-writing`（その中で `japanese-tech-writing` も読まれる）
2. `natural-japanese`
3. 執筆後に、校正として `textlint-rule-preset-ja-technical-writing`、`textlint-rule-preset-ja-technical-writing`、`lycorp_ja_text_analysis` を使う
