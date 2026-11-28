# MCP 接続手順: lycorp_ja_text_analysis

校正用 MCP（Yahoo! JLP 日本語テキスト解析）の接続手順。ツール名、コマンド名、設定ファイルの場所といった環境固有の話は、このファイルに隔離する。

## 前提

- Yahoo! デベロッパーネットワークで取得した Client ID（AppID）を使う。取得は使用者自身が行う。
- 実値はこのスキルフォルダには書かない。置き場所は次の設定ファイルだけとする。

## 設定ファイルと優先順位

`<Client ID>` の実値は、スキル共通の設定ファイル `skills.config.json` で管理する。探す順番は次の通りで、ファイル単位で決める。キーごとに混ぜない。

1. ホーム直下の `skills.config.json` があれば、それだけを使う。もう一方は探さない。
2. なければ、共有側の `.agents/skills.config.json` を使う。
3. どちらもなければ未設定として扱い、`../templates/skills.config.json.example` を見本に、作成を案内する。

読み込んだときは、どちらのファイルを使ったかを必ず使用者に伝える。古いファイルが残っていると、もう一方が更新されても効かない（シャドーイング）ため、黙って進めない。
`client_id` が `<Client ID>` のままなら、ファイルがあっても未設定として扱う。

形式は次の通り。

```json
{
  "japanese-writing": {
    "lycorp_ja_text_analysis": {
      "client_id": "<Client ID>"
    }
  }
}
```

## 各ツールへの配布

設定ファイルの値を読み、`../templates/` の各テンプレートの `<Client ID>` を置き換えて、それぞれのツールの設定へ反映する。ツールは自分の設定ファイルしか読まないため、この配布が要る。

### AGENTS

まず、登録の方法によらず、必ず `~/.agents/settings.json` を用意する。

- なければ新規作成し、`../templates/claude-code-mcp.json` の内容（`<Client ID>` を置き換えたもの）をそのまま書く。
- あれば追記とし、`mcpServers` の中に `lycorp_ja_text_analysis` を追加する。他のキーや、登録済みの他のサーバーは上書きしない。

### Claude Code

コマンドで登録する（user スコープ）。

```bash
claude mcp add \
  --transport http lycorp_ja_text_analysis https://jlp.yahooapis.jp/mcp \
  --header "User-Agent: Yahoo AppID: <Client ID>" \
  --scope user
```

JSON で書く場合は `../templates/claude-code-mcp.json` を使う。記述先は Claude Code の JSON 設定（`~/.claude.json` など、Windows では `%USERPROFILE%\.claude.json`）へ追記とし、`mcpServers` の中に `lycorp_ja_text_analysis` を追加する。他のキーや、登録済みの他のサーバーは上書きしない。

### Claude Desktop

`claude_desktop_config.json` に `../templates/claude-desktop-config.json` の内容を書く。Desktop はリモート HTTP に直接つなげないため、`mcp-remote` 経由にする。

### Codex

`~/.codex/config.toml` に `../templates/codex-config.toml` の内容を書く。

## 反映後の確認

- `~/.agents/settings.json` が存在し、`mcpServers` の中に `lycorp_ja_text_analysis` が入っていることを確認する。
- 各ツールを再起動し、`lycorp_ja_text_analysis` が接続先として見えるかを確認する。
- Claude Code では `claude mcp list` で登録を確認する。
- 日本語の短い文を1つ校正にかけて、結果が返ることを確認する。

## Client ID を変えたとき

設定ファイルの値を書き換え、各ツールへ再配布する。配布先の設定ファイルに古い値が残っていないかを確認する。
