# 表示パターン検証用

`doc/reference/links.md`・`doc/issue-references.md` で表示に問題があった4パターンの、書き方の違いを集めたファイルです。

## 1. 参照の形のリンク

- 通常の形: [MDN][mdn]
- ラベルの大文字小文字が違う（同じものとして扱われる）: [MDN][MDN-Label]
- 省略形（`[text][]`）: [example][]
- さらに短い形（`[text]` だけ）: [nodejs]
- 定義が存在しない（リンクにならず文字のまま）: [なし][undefined-label]

[mdn]: https://developer.mozilla.org/ja/
[mdn-label]: https://developer.mozilla.org/ja/docs/Web
[example]: https://example.com "タイトル付き（ダブルクォート）"
[nodejs]: <https://nodejs.org/ja> 'タイトル付き（シングルクォート、URLは山かっこ）'

## 2. Issueなどへの相対リンク

このファイルの場所は `/kikucyo/nestraTestOpenRepo/blob/main/doc/patterns.md` です。

- Issue #3: [#3](../../../issues/3)
- Issue一覧: [Issues](../../../issues)
- PR一覧: [Pull requests](../../../pulls)
- ディレクトリ表示: [docフォルダ](../../../tree/main/doc)
- ルートからのパス: [#2](/kikucyo/nestraTestOpenRepo/issues/2)
- 同じフォルダのファイル: [links.md](reference/links.md)
- 見出しへのリンク: [1. 参照の形のリンク](#1-参照の形のリンク)

## 3. 外部の画像

- 通常の形:
  ![GitHubのロゴ](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
- タイトル付き:
  ![ロゴ](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png "GitHub Mark")
- 参照の形の画像: ![ロゴ][logo]
- 画像をリンクにしたもの:
  [![ロゴ](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)](https://github.com)
- SVGのバッジ: ![license](https://img.shields.io/badge/license-MIT-blue.svg)
- HTMLのimgタグ（サイズ指定）:
  <img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" width="48" alt="ロゴ">
- 存在しない画像: ![壊れた画像](https://example.com/not-found.png)

[logo]: https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png

## 4. 短い形の参照

※ リポジトリ内のファイルでは、GitHubもこれらをリンクにしません（Issue・PR・コメントでのみリンクになります）。

- 別リポジトリ（公開）: kikucyo/nestraTestOpenRepo#3
- 別リポジトリ（非公開）: kikucyo/kikucyo-nestraTestCloseRepo#2
- GH形式: GH-2
- コミットのSHA（短縮）: 6459aaa
- コミットのSHA（完全）: 6459aaa51664ef48ded5627089463f0098b63378
- 別リポジトリのコミット: kikucyo/nestraTestOpenRepo@6459aaa
