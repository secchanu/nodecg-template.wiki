※[[NodeCG]]の導入を先に済ませてください

## 導入

NodeCG の bundles フォルダをターミナルで開く

その後  
使用するバンドルの Code から HTTPS の URL をコピー

![コードのクローン用URL](https://github.com/secchanu/nodecg-template/wiki/image/git_clone.png)

ダウンロード

```shell
git clone コピーしたURL
```

ディレクトリの移動

```shell
cd バンドル名
```

依存関係のインストール

```shell
pnpm install
```

ビルド

```shell
pnpm run build
```

設定ファイルの生成

```shell
nodecg defaultconfig
```

nodecg フォルダ内の cfg フォルダに`バンドル名.json`が生成されるので
必要に応じて変更する

以後、[[NodeCG]]の実行を行うことで使用できる
