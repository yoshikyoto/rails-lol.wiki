# node

```
npm install -g n
n latest
node -v
```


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

# ESLint

```
yarn add --dev eslint eslint-config-airbnb eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-react babel-eslint eslint-loader
```

* `.eslitrc`にeslitの設定を追加
* webpack.config.js に追加でビルド時にeslintが走る
