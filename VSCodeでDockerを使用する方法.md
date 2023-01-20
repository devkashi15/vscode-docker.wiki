# このQiitaを参考に、VSCodeでDockerを使用する方法をまとめる
https://qiita.com/Teach/items/ca09b8882f519dca600c

# 手順
## VSCode環境構築
1. VSCodeをインストールする。
2. VSCodeの拡張機能「Docker」をインストールする。

## NodeJS環境を作る
1. 適当な場所に`nodejssample`というフォルダを作成する。
2. そのフォルダ直下に`docker-compose.yml`というファイルを作成する。

> `version: "3"                `<br>
> `services:                   `<br>
> `    node:                   `<br>
> `       image: node:14.10    `<br>
> `       volumes:             `<br>
> `           - .:/project     `<br>
> `       tty: true            `<br>
> `       working_dir: /project`<br>
> `       command: bash        `

3. 同じ階層に`app.tsx`を作成する。

> `const main = () => {             `<br>
> `    console.log("hello nodejs!");`<br>
> `}                                `<br>
> `                                 `<br>
> `main();                          `

4. VSCodeのターミナルで、docker-compose.ymlのある階層で以下のコマンドを実行する。

> `docker-compose up -d`

すると以下のような画面になる。

> `nodejssample $ docker-compose up -d`<br>
> `Creating network "nodejssample_default" with the default driver`<br>
> `4f250268ed6a: Pull complete1b49aa113642: Pull complete`<br>
> `c159512f4cc2: Pull complete8439168fd8dc: Pull complete55abbc6cc158: Pull completee5c5821cd889: Pull complete5a7679f70bad: Pull completed827e86d1182: Pull complete2484b06a6da1: Pull complete`<br>
> `Digest: sha256:21658666c0eabc9006b279e826e540d20e2c835507347d9c2f3f7dd5820ec9e3`<br>
> `Status: Downloaded newer image for node:14.10`<br>
> `Creating nodejssample_node_1 ... done`

仮想環境が起動できたので、次はその仮想環境でnodejsを動かす。

5. サイドメニューの`CONTAINERS`から`node:14:10`を選択し、右クリック > Attach Shell をクリックする。

以下のような表示になれば、コンテナの中に入った状態となる。

> `実行するタスク: docker exec -it 0123456789012345678901234567890123456789012345678901234567890123456789 bash`

nodejs環境のコンテナなので、nodejsが使用できるかを確認する。

> `node -v        `<br>
> 出力結果：`v14.10.1`

`app.tsx`を実行してみる。

> `node app.tsx         `<br>
> 出力結果：`hello nodejs!`


## 仮想環境を削除する

1. サイドメニューの`CONTAINERS`から`node:14:10`を選択し、右クリック > Remove をクリックする。

