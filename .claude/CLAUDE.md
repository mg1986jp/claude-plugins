# claude-plugins の決まり

マーケットプレイス `mg1986jp` の一覧（`.claude-plugin/marketplace.json`）を置くリポジトリ。プラグインの中身は、プラグインごとに別のリポジトリにある。

- **README.md**：頭の説明と「仕組み」のほかは、一覧の登録と一覧の更新だけを書く。プラグインの一覧は marketplace.json だけに書き、README に表を作らない。プラグインごとの入れ方・更新・使い方は、それぞれのプラグインのリポジトリの README に書く。一覧に行を足す手順など、持ち主のための決まりは、このファイルに書く
  - プラグインを足したら、そのプラグインのリポジトリの README に、一覧の登録（`marketplace add mg1986jp/claude-plugins`）からプラグインを入れるまでの手順を書く

## プラグインを一覧に足すときの決まり

- プラグインのリポジトリを作るのとあわせて、`.claude-plugin/marketplace.json` の `plugins` に1行足す PR を出す
- 足す行には、`name`、`source`、`description` の3つを書く。プラグインのリポジトリは、一番上に `.claude-plugin/plugin.json` を置く

  ```json
  {
    "name": "（プラグインの名前）",
    "source": { "source": "url", "url": "https://github.com/mg1986jp/（リポジトリ）.git" },
    "description": "（プラグインの plugin.json の description と同じ文）"
  }
  ```

- **source**：`"github"` ではなく `"url"` にして、https の `.git` の URL で指す（#1。2026-12-07 に持ち主と決めた）
  - 理由：`"github"` だと、Claude Code は SSH で取りに行く。そのため、SSH の鍵がない人は、Claude Code の中で入れるときと更新するときに失敗する。公開のリポジトリは、https ならログインなしで誰でも取れるので、`"url"` と https で指せば、誰でも入れられる
- **version**：各プラグインのリポジトリの `.claude-plugin/plugin.json` にだけ書き、一覧には書かない。版を上げるときも、このリポジトリは触らない（両方に書くと `plugin.json` の版が使われ、`claude plugin validate` が警告を出す）
  - プラグインを直して使う人に届けるときは、プラグインのリポジトリで `plugin.json` の `version` を上げる。Claude Code は、プラグインの版が変わったときだけ更新する。版を上げずに push すると、使う人が更新しても `is already at the latest version` と出て、新しい中身は届かない
- **名前**：プラグインの名前は `claude-` で始めない（`claude plugin validate` がエラーにする、予約の名前）。一覧の `name` は、プラグインの `plugin.json` の `name` と同じにする
- **説明の文**：一覧の `description` には、プラグインの `plugin.json` の `description` と同じ文を書く。入れる前の一覧の画面には、一覧に書いた項目だけが出る（Claude Code は、ほかのリポジトリの `plugin.json` を、入れるときに初めて読む）
- **確かめ**：PR を作る前に、このリポジトリの一番上で次の3つを実行する

  ```bash
  claude plugin validate .
  gh repo view mg1986jp/（リポジトリ） --json visibility --jq .visibility
  git -c credential.helper= ls-remote --symref https://github.com/mg1986jp/（リポジトリ）.git HEAD
  ```

  - 1行目で、エラーがないことを確かめる。`claude plugin validate` は、ほかのリポジトリを読みに行かない
  - 2行目で、`PUBLIC` と出ることを確かめる。出なければ、この一覧には足さない。この一覧に並べるのは、公開のプラグインだけ
  - 3行目で、ログインを聞かれずに、`HEAD` で終わる行（`ref: refs/heads/（既定のブランチ）` の行と、コミットの番号の行）が出ることを確かめる。ログイン情報を使わずに、`url` に書いた URL で取れることの確かめ（`-c credential.helper=` で、その PC に保存してあるログイン情報を、このコマンドでだけ使わないようにしている）。ログインを聞かれたり、`HEAD` の行が出なかったりしたときは、`url` の打ち間違い（ログインを聞かれたら、何も入れずに Ctrl+C で止める）
  - merge したあとに、足したプラグインを一度入れて確かめる
