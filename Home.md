## 前提

node version 6.9.1

```
$ npm init -y # 初期化
$ npm install --save react react-dom # 実際のアプリで使うモジュールは --save
$ npm install --save-dev babel-core babel-loader babel-preset-es2015 babel-preset-react webpack # ビルド時に使うのは--save-dev
```

## webpackの設定

webpackの設定は `webpack.config.js`  
Babelの設定は `.babelrc` というファイルに記述される

元のjsファイルは、 `src/main.js`  

webpack後のjsファイルは、 `public/bundle.js`


## Webpack

```
$ ./node_modules/.bin/webpack
```


## 開発用サーバーの起動

```
$ ./node_modules/.bin/webpack-dev-server
```

起動するサーバーには

```
http://localhost:8080/
```

