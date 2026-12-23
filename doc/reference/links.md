# 参考リンク集

URLを含むドキュメントの取り込み検証用です。書き方のパターンを一通り含めています。

## 1. そのまま書いたURL（自動リンク）

公式ドキュメント: https://docs.github.com/ja

## 2. Markdownリンク

- [GitHub REST API ドキュメント](https://docs.github.com/ja/rest)
- [Node.js 公式サイト](https://nodejs.org/ja)

## 3. 山かっこで囲んだURL

<https://www.example.com/path/to/page?query=1&lang=ja#section>

## 4. 参照形式のリンク

詳しくは [MDN Web Docs][mdn] と [example][ex] を参照してください。

[mdn]: https://developer.mozilla.org/ja/
[ex]: https://example.com "Example Domain"

## 5. 画像リンク

![GitHubのロゴ](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

## 6. リポジトリ内の相対リンク

- [使い方](../commands.md)
- [設定ファイルの説明](../config.md#設定ファイル)
- [README](../../README.md)

## 7. 別リポジトリへのリンク

- 公開リポジトリのIssue: https://github.com/kikucyo/nestraTestOpenRepo/issues/1
- 非公開リポジトリのファイル（権限がないと見えない）: https://github.com/kikucyo/kikucyo-nestraTestCloseRepo/blob/main/doc/api.md

## 8. コードブロック内のURL（リンクにならない）

```bash
curl https://api.github.com/repos/kikucyo/nestraTestOpenRepo
```

インラインコード内のURL: `https://example.com/not-a-link`
