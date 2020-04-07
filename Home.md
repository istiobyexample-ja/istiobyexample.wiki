Welcome to the istiobyexample-ja wiki!

This is a project to translate [askmeegs/istiobyexample](https://github.com/askmeegs/istiobyexample).

## 前準備

- Hugo > 0.60
    - `sudo snap install hugo`や`sudo apt install hugo`によりインストール可能(ubuntu)
    - snapの方がバージョンが新しい
    - [docker](https://hub.docker.com/r/jguyomard/hugo-builder/)を利用することも可能

## 翻訳方法

**翻訳者の対応**

1. 本プロジェクトをフォークする，もしくはmasterブランチから新規ブランチを作成
1. [`./content/<article>`](https://github.com/istiobyexample-ja/istiobyexample/tree/master/content)を翻訳する。翻訳は2行目のtitleも含む
1. [`./data/items.toml`](https://github.com/istiobyexample-ja/istiobyexample/blob/master/data/items.toml)から翻訳したページの`title`を修正する。これがトップページでの記事リンクタイトルとなる
1. hugoでビルドできるか，表示が崩れていないかをチェックする。方法は大きく以下2種
    - `hugo server`でテストサーバを起動し，`localhost:1313`にブラウザアクセス
    - `hugo -t hugo-notepadium --minify --enableGitInfo`でビルドし，`./docs`以下を確認
1. masterにPull Request

**mergeした人の対応**

1. Merge後にmasterブランチにて`./deploy.sh`(git pushまで実行されるため注意)

## 翻訳ルール

（随時更新）
- フォーマットとして日本語と英語が混在する場合は英語の前後をスペースでは挟む
- 英語の固有名詞は英語のまま（Namespace, Deployment等）
- リンク先の記事・ページに日本語版があれば日本語版をリンクする。ref: https://github.com/istiobyexample-ja/istiobyexample/pull/5#issuecomment-606370110

## 用語
- canary カナリア
- proxy プロキシー

## 仕様メモ

- Hugoを使った静的ページをgithub-pagesで公開している
    - `hugo -t hugo-notepadium`にて静的ページをビルド
    - `--minify`付与でコンパクション
    - `--enableGitInfo`付与でlastmodがcommit時の時刻となる
- `./docs`以下がgithub-pagesで公開される内容
    - gh-pagesはあるが使われていない模様
- `./config.toml`がサイト設定
- `./content`以下が記事
- `layout`や`assets`のファイルが`theme`にoverrideされる
    - `layout/index.html`がトップページ