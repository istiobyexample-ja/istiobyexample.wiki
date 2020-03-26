Welcome to the istiobyexample-ja wiki!

This is a project to translate [askmeegs/istiobyexample](https://github.com/askmeegs/istiobyexample).

## 前準備

- Hugo > 0.60
    - `sudo snap install hugo`や`sudo apt install hugo`によりインストール可能(ubuntu)
    - snapの方がバージョンが新しい
    - [docker](https://hub.docker.com/r/jguyomard/hugo-builder/)を利用することも可能

## 翻訳方法

1. 本プロジェクトをフォークする，もしくはmasterブランチから新規ブランチを作成
2. `./content/<article>`を翻訳。翻訳は2行目のtitleも含む
3. 動作確認。hugoでビルドできるか，表示が崩れていないか。方法は大きく以下2種
    - `hugo server`でテストサーバを起動し，`localhost:1313`にブラウザアクセス
    - `hugo -t hugo-notepadium --minify --enableGitInfo`でビルドし，`./docs`以下を確認
4. masterにPull Request
5. Merge後にmasterブランチにて`./deploy`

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