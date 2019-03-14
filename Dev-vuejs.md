このドキュメントでは、Vuejsをビルドする方法を説明する。

## 前提

* nodejsがインストールされていること


## NodejsをCentOSにインストールする方法

この手順はプロビジョニングの状態が古い状態のVagrant環境で実施する。

```
curl --silent --location https://rpm.nodesource.com/setup_8.x | sudo bash -
sudo yum install -y nodejs
```

過去の手順で古いnodejsがインストールされている場合は、事前に `sudo yum remove -y nodejs` コマンドを実行しておくこと。

インストール後に、 `node --version` コマンドの結果が、`v8.4.0` となっていることを確認する。


## ビルド方法

ゲストOSに `vagrant ssh` で接続し下記コマンドを実行。

```
php ./bin/webpack-watcher.php
```

このコマンドはフォアグラウンドで動作し、`frontend/*.(vue|js)`が変更されると自動的にビルドが実行される。

### Windows環境でのビルド

ビルドにはGitBashを使用する必要がある。

```
.\\node_modules\\webpack\\bin\\webpack.js --config config\\webpack\\development.js --watch --progress --color
```

## ストーリーブックの表示方法

このコマンドの実行にはnodejsのバージョン8以降がインストールされている必要があります。

下記コマンドでstorybookサーバを起動し、ブラウザで `http://192.168.33.10:6006/` にアクセスする。
ホストOS側で実行した場合は、 `http://localhost:6006/` にアクセスする。

```
cd {プロジェクトルート}/frontend
npm run storybook
```

正常に起動すると、下記出力が得られる。

```
> @ storybook /var/www/html/alis2
> start-storybook -p 6006

@storybook/vue v3.2.5

=> Loading custom .babelrc
=> Loading custom addons config.
=> Using default webpack setup based on "vue-cli".
webpack built 8624c9592c45ea3cf801 in 10014ms
Storybook started on => http://localhost:6006/
```
