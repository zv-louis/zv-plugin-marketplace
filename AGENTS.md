# AGENTS.md

このファイルは、本リポジトリで作業するエージェント向けの基本情報をまとめたものです。

## プロジェクト概要

zv-marketplace は、Claude Code と Codex のプラグインを配布するためのマーケットプレイスです。マーケットプレイス名は、どちらも `zv-plugins` です。

- プラグインの実体は持たず、各プラグインの GitHub リポジトリを参照するカタログだけを管理します。カタログは 2 つあります（Claude Code 用の `.claude-plugin/marketplace.json` と、Codex 用の `.agents/plugins/marketplace.json`）。
- 本リポジトリは GitHub の `zv-louis/zv-plugin-marketplace` にあります。
- ライセンスは MIT です。

## 登録しているプラグイン

| プラグイン名 | リポジトリ |
| --- | --- |
| `madr-manager` | `zv-louis/madr-manager` |
| `mktotp-mcp` | `zv-louis/mktotp` |
| `updsts-mcp` | `zv-louis/updsts` |

プラグイン名は、各リポジトリの `.claude-plugin/plugin.json` の `name` と同じです。リポジトリ名とは一致しないものがあります。

## ディレクトリ構成

```txt
.
├── .agents/
│   └── plugins/
│       └── marketplace.json     # Codex 用のカタログ
├── .claude-plugin/
│   └── marketplace.json         # Claude Code 用のカタログ
├── .claude/
│   └── CLAUDE.md                # AGENTS.md を読み込むだけのファイル
├── AGENTS.md                    # 本ファイル
├── README.md                    # 英語版 README
├── README_ja.md                 # 日本語版 README
├── LICENSE
└── zv-marketplace.code-workspace
```

## marketplace.json の書き方（Claude Code 用）

`.claude-plugin/marketplace.json` のプラグインのエントリは、次の形で書きます。

```json
{
  "name": "madr-manager",
  "description": "プラグインの説明",
  "source": {
    "source": "github",
    "repo": "zv-louis/madr-manager"
  }
}
```

- **`source` には GitHub のリポジトリを指定する。** 相対パスは使わず、`plugins/` のようなローカルのディレクトリにプラグインを置かない。そのため、`metadata.pluginRoot` は設定していない。
- **`version`、`author`、`license` は書かない。** 外部ソースのプラグインでは、各リポジトリの `plugin.json` の内容が使われる。marketplace.json にも書くと、バージョンを上げるたびに二重に更新することになる。
- **`description` だけは書く。** プラグインの一覧には marketplace.json の内容が表示され、インストール前は `plugin.json` を取得しないため。説明文を変えたら、marketplace.json も更新する。
- **`name` は `plugin.json` の `name` に合わせる。** インストールのコマンドは `/plugin install {name}@zv-plugins` になる。

### プラグインを追加する手順

1. 追加するリポジトリで、`.claude-plugin/plugin.json` がコミットされ、GitHub に push されていることを確認する。
2. marketplace.json の `plugins` に、上の形でエントリを追加する。
3. `.agents/plugins/marketplace.json` にも、同じ `name` のエントリを追加する（次節）。
4. README.md と README_ja.md の「Plugins」「プラグイン」の一覧に、同じプラグインを追加する。
5. `claude plugin validate .` で `.claude-plugin/marketplace.json` を検証する。
6. Codex でも入ることを確かめる（次節の「確認の手順」）。

## .agents/plugins/marketplace.json の書き方（Codex 用）

Codex は `source` に `github` を解釈できないため、Claude Code 用とは別のファイルで管理します。エントリは、次の形で書きます。

```json
{
  "name": "madr-manager",
  "source": {
    "source": "url",
    "url": "https://github.com/zv-louis/madr-manager.git"
  },
  "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
  "category": "Productivity"
}
```

- **`source` は `"source": "url"` で、GitHub の `.git` URL を指定する。** プラグインがリポジトリのルートにある場合の書き方。`git-subdir` に `path: "./"` を渡す書き方は通らない。
- **`policy` と `category` は必須。** 省略しない。
- **`description`、`version`、`author`、`owner`、`$schema` は書かない。** Codex の docs に載っていない。バージョンは、各リポジトリの manifest から取られる。
- **`name` は、`.claude-plugin/marketplace.json` のエントリと同じにする。** マーケットプレイスの `name` も、同じ `zv-plugins`。
- **プラグイン側のリポジトリに `.codex-plugin/` は要らない。** Codex は `.claude-plugin/plugin.json` と `.mcp.json` をそのまま読む（実機で確認済み）。
- **置き場所は `.agents/plugins/` だけ。** `.codex/plugins/`、`.codex-plugin/`、`.codex/` に置いても、Codex は認識しない。
- **2 つのカタログは、プラグインの一覧を一致させる。** 追加、削除、名前の変更は、両方に反映する。

### 確認の手順

`~/.codex/config.toml` が書き換わるので、先にバックアップを取り、終わったら元に戻す。

```bash
cp ~/.codex/config.toml /tmp/config.toml.bak
codex plugin marketplace add .
codex plugin add {name}@zv-plugins
codex mcp list                      # MCP サーバー型なら、サーバーが出る
codex plugin remove {name}@zv-plugins
codex plugin marketplace remove zv-plugins
rm -rf ~/.codex/plugins/cache/zv-plugins
diff ~/.codex/config.toml /tmp/config.toml.bak
```

## README の方針

- README.md（英語）と README_ja.md（日本語）は、同じ内容を保つ。片方を直したら、もう片方にも反映する。
- プラグインの一覧は、2 つの marketplace.json に登録している内容と一致させる。
- Codex の使い方（`codex plugin marketplace add`、`codex plugin add`）も、両方の README に同じ内容で書く。

## IDE のプラグイン検証

VSCode 拡張のプラグイン検証は、有効な属性（たとえばスキルファイルの `allowed-tools`）に警告を出すことがあります。
こうした警告に対応する前に、プラグインの仕様や、このリポジトリの他のスキルファイルと照らして、本当に無効かどうかを確認してください。
IDE の警告だけを根拠に、属性を削除したり変更したりしないでください。

## コミットメッセージ

`feat:`、`mod:`、`wip:` のように、先頭に変更の種類を付けます。
