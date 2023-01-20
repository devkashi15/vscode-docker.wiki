# このQiitaを参考に、VSCodeでDockerを使用する方法をまとめる
https://qiita.com/Teach/items/ca09b8882f519dca600c

# 手順
## VSCode環境構築
1, VSCodeをインストールする。
2. VSCodeの拡張機能「Docker」をインストールする。

## NodeJS環境を作る
1. 適当な場所に`nodejssample`というフォルダを作成する。
2. そのフォルダ直下に`docker-compose.yml`というファイルを作成する。

***
`version: "3"                `<br>
`services:                   `<br>
`    node:                   `<br>
`       image: node:14.10`<br>
`       volumes:             `<br>
`           - .:/project     `<br>
`       tty: true            `<br>
`       working_dir: /project`<br>
`       command: bash        `<br>
***

