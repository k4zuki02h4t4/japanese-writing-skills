Japanese writing skills
====

## Install

```bash
npm install -g textlint @textlint-ja/textlint-rule-preset-ai-writing textlint-rule-preset-ja-technical-writing
```

## .textlintrc.json 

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
