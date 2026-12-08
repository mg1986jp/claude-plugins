# claude-plugins

mg1986jp が作った Claude Code のプラグインの一覧（マーケットプレイス `mg1986jp`）です。このリポジトリには一覧（`.claude-plugin/marketplace.json`）だけを置きます。プラグインの中身は、プラグインごとに別のリポジトリにあります。

## 仕組み

- 一覧（`.claude-plugin/marketplace.json` の `plugins`）は、プラグインの名前、説明、そのプラグインのリポジトリを並べたものです
- プラグインを入れると、Claude Code が、一覧に書いたプラグインのリポジトリから取ってきます。不具合や要望は、それぞれのプラグインのリポジトリの issue に書いてください

## 一覧の登録

ターミナルで、次の1行を実行します（Mac と Windows で同じです）。

```bash
claude plugin marketplace add mg1986jp/claude-plugins
```

- このリポジトリを、マーケットプレイス `mg1986jp` として登録します。PC ごとに1回だけです
- Claude Code のセッションの中では、`/plugin marketplace add mg1986jp/claude-plugins` を実行します

入れられるプラグインは、[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) の `plugins` にあります。プラグインの入れ方と使い方は、それぞれのプラグインのリポジトリの README を見てください。

## 一覧の更新

ターミナルで、次の1行を実行します（Mac と Windows で同じです）。

```bash
claude plugin marketplace update mg1986jp
```

- 一覧を新しくすると、新しく足したプラグインが選べるようになります
- **自動の更新**：公式のもの以外のマーケットプレイスは、初めは自動で更新されません。自動で更新したいときは、Claude Code の `/plugin` の Marketplaces で、`mg1986jp` の自動の更新をオンにします
