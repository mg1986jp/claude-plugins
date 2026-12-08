# claude-plugins の決まり

マーケットプレイス `mg1986jp` の一覧（`.claude-plugin/marketplace.json`）を置く公開のリポジトリ。

- README.md には、使う人向けの一覧の登録と更新だけを書く。プラグインごとの入れ方と使い方は、それぞれのプラグインのリポジトリの README に書く

## 一覧に行を足すとき

`source` は `"url"` にして、https の `.git` の URL で指す。

```json
"source": { "source": "url", "url": "https://github.com/mg1986jp/（リポジトリ）.git" }
```

- 理由：`"github"` にすると、Claude Code は SSH で取りに行くので、SSH の鍵がない人は入れられない。公開のリポジトリは、https ならログインなしで誰でも取れる
