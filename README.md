# claude-plugins

mg1986jp が作った Claude Code のプラグインの一覧（マーケットプレイス `mg1986jp`）です。このリポジトリには一覧（`.claude-plugin/marketplace.json`）だけを置きます。プラグインの中身は、プラグインごとに別のリポジトリにあります。

## 仕組み

- 一覧は、プラグインの名前と、そのプラグインのリポジトリ（GitHub の `owner/repo`）を並べたものです
- プラグインを入れると、Claude Code が、一覧に書いたプラグインのリポジトリを clone します。プラグインの版（`plugin.json` の `version`）、issue、PR、テストは、それぞれのリポジトリにあります
- 非公開のプラグインも、一覧に名前と置き場所が見えます。中身は非公開のリポジトリにあるので、そのリポジトリを読めない人は入れられません。入れられないのはそのプラグインだけで、ほかのプラグインは入れられます

## 入れ方

ターミナルで、次の2つを順に実行します（Mac と Windows で同じです）。

```bash
claude plugin marketplace add mg1986jp/claude-plugins
claude plugin install voice-reply@mg1986jp
```

- 1行目で、このリポジトリをマーケットプレイス `mg1986jp` として登録します。PC ごとに1回だけです
- 2行目で、プラグインを入れます。`voice-reply` のところを、下の「プラグインの一覧」の名前に変えると、ほかのプラグインを入れられます
- Claude Code のセッションの中では、`/plugin marketplace add mg1986jp/claude-plugins` と `/plugin install voice-reply@mg1986jp` を順に実行します
- **実行結果**：次に起動した Claude Code から、そのプラグインが使えます。起動中のセッションで使うときは、`/reload-plugins` を実行します
- **うまくいかないとき**：`Failed to clone repository` と `Repository not found` が出るときは、そのプラグインのリポジトリを、その PC から読めていません
  - 公開のプラグインなら、`owner/repo` の打ち間違いか、GitHub につながらないことが考えられます
  - 非公開のプラグインは、そのリポジトリを読めるアカウントの PC でだけ入れられます。読めるのに失敗するときは、git がパスワードを聞かずに clone できるようにします（`gh auth login` のあとに `gh auth setup-git`、または SSH の鍵を ssh-agent に入れる）。Claude Code は、プラグインを clone するときにパスワードを聞きません

## プラグインの一覧

| 名前 | 何をするか | リポジトリ | 公開 |
| :- | :- | :- | :- |
| `voice-reply` | Claude Code の返事を声で読み上げる（選んだ声の読み上げエンジン（AivisSpeech Engine、VOICEVOX ENGINE）が動いていればその声、なければ OS 標準の声） | [mg1986jp/claude-voice-reply](https://github.com/mg1986jp/claude-voice-reply) | 公開 |
| `voice-reply-dev` | claude-voice-reply の開発でだけ使う、公開しないスキル（読み上げエンジンの新しい版と、版を上げる自動の仕組みの様子を調べて報告する） | mg1986jp/claude-voice-reply-private | 非公開 |

## 更新の仕方

プラグインの新しい版が出たら、各 PC で次の2つを順に実行します（`voice-reply` のところは、更新するプラグインの名前）。

```bash
claude plugin marketplace update mg1986jp
claude plugin update voice-reply@mg1986jp
```

- 1行目で一覧を新しくし、2行目でプラグインを新しい版にします
- **実行結果**：次に起動した Claude Code から、新しい版が使えます。起動中のセッションでは、`/reload-plugins` を実行します
- **新しい版が届かないとき**：`is already at the latest version` と出るときは、そのプラグインの `plugin.json` の版が上がっていません。Claude Code は、プラグインの版が変わったときだけ更新します
- **自動の更新**：公式のもの以外のマーケットプレイスは、初めは自動で更新されません。自動で更新したいときは、Claude Code の `/plugin` の Marketplaces で、`mg1986jp` の自動の更新をオンにします

## 新しいプラグインを足すとき

- プラグインのリポジトリを作るのとあわせて、このリポジトリの `.claude-plugin/marketplace.json` の `plugins` に1行足す PR を出します。README の「プラグインの一覧」の表にも1行足します
- 足す行には、`name`（プラグインの `plugin.json` の `name` と同じ）、`source`（`{ "source": "github", "repo": "mg1986jp/（リポジトリ）" }`）、`description`（プラグインの `plugin.json` の `description` と同じ文）を書きます。プラグインのリポジトリは、一番上に `.claude-plugin/plugin.json` を置きます
- 説明の文は、一覧の側にも書きます。入れる前の一覧の画面には、一覧に書いた項目だけが出ます（Claude Code は、ほかのリポジトリの `plugin.json` を、入れるときに初めて読みます）
- 版（`version`）は、プラグインの `plugin.json` でだけ上げます。このリポジトリの一覧には版を書かず、版を上げるときもこのリポジトリは触りません（両方に書くと `plugin.json` の版が使われ、`claude plugin validate` が警告を出します）
- PR を作る前に、このリポジトリの一番上で次を実行し、エラーがないことを確かめます

  ```bash
  claude plugin validate .
  ```

  `claude plugin validate` は、ほかのリポジトリを読みに行きません。`repo` の打ち間違いは、入れるときに初めて分かるので、足したプラグインを一度入れて確かめます
