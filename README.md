# claude-plugins

mg1986jp が作った Claude Code のプラグインの一覧（マーケットプレイス `mg1986jp`）です。このリポジトリには一覧（`.claude-plugin/marketplace.json`）だけを置きます。プラグインの中身は、プラグインごとに別のリポジトリにあります。

## 仕組み

- 一覧は、プラグインの名前と、そのプラグインのリポジトリを並べたものです
- プラグインを入れると、Claude Code が、一覧に書いたプラグインのリポジトリから取ってきます。不具合や要望は、それぞれのプラグインのリポジトリの issue に書いてください

## 一覧の登録

ターミナルで、次の1行を実行します（Mac と Windows で同じです）。

```bash
claude plugin marketplace add mg1986jp/claude-plugins
```

- このリポジトリを、マーケットプレイス `mg1986jp` として登録します。PC ごとに1回だけです
- Claude Code のセッションの中では、`/plugin marketplace add mg1986jp/claude-plugins` を実行します

プラグインの入れ方と使い方は、下の表からそれぞれのリポジトリの README を見てください。

## プラグインの一覧

| 名前 | 何をするか | リポジトリ |
| :- | :- | :- |
| `voice-reply` | Claude Code の返事を声で読み上げる（選んだ声の読み上げエンジン（AivisSpeech Engine、VOICEVOX ENGINE）が動いていればその声、なければ OS 標準の声） | [mg1986jp/claude-voice-reply](https://github.com/mg1986jp/claude-voice-reply) |

## 一覧の更新

ターミナルで、次の1行を実行します（Mac と Windows で同じです）。

```bash
claude plugin marketplace update mg1986jp
```

- 一覧を新しくすると、新しく足したプラグインが選べるようになります
- **自動の更新**：公式のもの以外のマーケットプレイスは、初めは自動で更新されません。自動で更新したいときは、Claude Code の `/plugin` の Marketplaces で、`mg1986jp` の自動の更新をオンにします
