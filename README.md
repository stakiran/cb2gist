# cb2gist
A CLI tool that creates a public GitHub Gist from clipboard contents and opens it in your browser.

## これは何？
クリップボード内容を public gist として登録したあと、その url をブラウザで開きます。

またガードレールとして、クリップボード内の行数が少ない（3行以下）と処理を中止します。パスワードなどセンシティブな文字列を誤って投稿するのを防ぐためです。

## サンプル
作者の Gist にお越しください: [stakiran’s gists](https://gist.github.com/stakiran)

作者は cb2gist を使って、ctrl + alt + g キーで投稿できるようにしています。とてもかんたんなので、ちょっと共有したいものやとりあえず残したいものはすぐに共有できてしまいます。便利です。

## インストール
- cb2gist.py を動かせるライブラリをインストールする
- GITHUB_TOKEN に「gist(read and write)の権限つきのPAT」を指定する
- ラッパーをつくる
    - このリポジトリでは cb2gist.bat をつくり、さらにそれをショートカットキー一発で呼ぶための cb2gist.ahk（Auto Hotkey）を書いています。パスは正しく修正してください
