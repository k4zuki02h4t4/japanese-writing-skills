Japanese writing skills
====

## Install

```bash
npx skills add k4zuki02h4t4/japanese-writing-skills -g -y -s *
```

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
