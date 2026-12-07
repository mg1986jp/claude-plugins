# claude-plugins

mg1986jp が作った Claude Code のプラグインの一覧（マーケットプレイス `mg1986jp`）です。このリポジトリには一覧（`.claude-plugin/marketplace.json`）だけを置きます。プラグインの中身は、プラグインごとに別のリポジトリにあります。

## 仕組み

- 一覧は、プラグインの名前と、そのプラグインのリポジトリ（https の URL）を並べたものです
- プラグインを入れると、Claude Code が、一覧に書いたプラグインのリポジトリを clone します。プラグインの版（`plugin.json` の `version`）、issue、PR、テストは、それぞれのリポジトリにあります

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
- **うまくいかないとき**：`Failed to clone repository` と `Repository not found` が出るときは、そのプラグインのリポジトリを、その PC から読めていません。一覧の `url` の打ち間違いか、GitHub につながらないことが考えられます。GitHub につながることを確かめてから、もう一度2行目を実行してください

## プラグインの一覧

| 名前 | 何をするか | リポジトリ |
| :- | :- | :- |
| `voice-reply` | Claude Code の返事を声で読み上げる（選んだ声の読み上げエンジン（AivisSpeech Engine、VOICEVOX ENGINE）が動いていればその声、なければ OS 標準の声） | [mg1986jp/claude-voice-reply](https://github.com/mg1986jp/claude-voice-reply) |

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

## プラグインを一覧に足すときの決まり

- プラグインのリポジトリを作るのとあわせて、このリポジトリの `.claude-plugin/marketplace.json` の `plugins` に1行足す PR を出します。README の「プラグインの一覧」の表にも1行足します
- 足す行には、`name`、`source`、`description` の3つを書きます。プラグインのリポジトリは、一番上に `.claude-plugin/plugin.json` を置きます

  ```json
  {
    "name": "（プラグインの名前）",
    "source": { "source": "url", "url": "https://github.com/mg1986jp/（リポジトリ）.git" },
    "description": "（プラグインの plugin.json の description と同じ文）"
  }
  ```

- **source**：`"github"` ではなく `"url"` にして、https の `.git` の URL で指します
  - 理由：`"github"` だと、Claude Code は SSH で取りに行きます。そのため、SSH の鍵がない人は、Claude Code の中で入れるときと更新するときに失敗します。公開のリポジトリは、https ならログインなしで誰でも取れるので、`"url"` と https で指せば、誰でも入れられます
- **version**：各プラグインのリポジトリの `.claude-plugin/plugin.json` にだけ書き、一覧には書きません。版を上げるときも、このリポジトリは触りません（両方に書くと `plugin.json` の版が使われ、`claude plugin validate` が警告を出します）
- **名前**：プラグインの名前は `claude-` で始めません（`claude plugin validate` がエラーにする、予約の名前です）。一覧の `name` は、プラグインの `plugin.json` の `name` と同じにします
- **説明の文**：一覧の `description` には、プラグインの `plugin.json` の `description` と同じ文を書きます。入れる前の一覧の画面には、一覧に書いた項目だけが出ます（Claude Code は、ほかのリポジトリの `plugin.json` を、入れるときに初めて読みます）
- **確かめ**：PR を作る前に、このリポジトリの一番上で次の3つを実行します

  ```bash
  claude plugin validate .
  gh repo view mg1986jp/（リポジトリ） --json visibility --jq .visibility
  git -c credential.helper= ls-remote --symref https://github.com/mg1986jp/（リポジトリ）.git HEAD
  ```

  - 1行目で、エラーがないことを確かめます。`claude plugin validate` は、ほかのリポジトリを読みに行きません
  - 2行目で、`PUBLIC` と出ることを確かめます。出なければ、公開の一覧には足しません（公開しないプラグインは、非公開の一覧 claude-plugins-private に足します）
  - 3行目で、ログインを聞かれずに、`HEAD` で終わる行（`ref: refs/heads/（既定のブランチ）` の行と、コミットの番号の行）が出ることを確かめます。ログイン情報を使わずに、`url` に書いた URL で取れることの確かめです（`-c credential.helper=` で、その PC に保存してあるログイン情報を、このコマンドでだけ使わないようにしています）。ログインを聞かれたり、`HEAD` の行が出なかったりしたときは、`url` の打ち間違いです（ログインを聞かれたら、何も入れずに Ctrl+C で止めます）
  - merge したあとに、足したプラグインを一度入れて確かめます
