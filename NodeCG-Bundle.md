※[[NodeCG]]の導入を先に済ませてください

## 導入

NodeCG フォルダの中にある bundles フォルダをターミナルで開く

その後  
使用するバンドルの Code から HTTPS の URL をコピー

![コードのクローン用URL](https://github.com/secchanu/nodecg-template/wiki/image/git_clone.png)

ダウンロード

```shell
git clone コピーしたURL
```

移動

```shell
cd バンドル名
```

必要なライブラリのインストール

```shell
npm ci
```

ビルド

```shell
npm run prod
```

以後、[[NodeCG]]の実行を行うことで使用できる
