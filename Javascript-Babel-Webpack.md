# Babel

JSXとかES2015をトランスパイルするやつ

```
cd lol
yarn add --dev babel-preset-env
```

設定

`lol/.babelrc` 

```
{
  "presets": ["env"]
}
```

# Webpack

```
yarn add --dev webpack webpack-cli babel-loader babel-core
```

`lol/webpack.config.js` を作成

* filepathとかは絶対PATHじゃないといけないっぽいのでちゃんとPATHモジュールを指定してやる

トランスパイル

```
yarn build:dev
```
