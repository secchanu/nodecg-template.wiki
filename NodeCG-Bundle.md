※[[NodeCGの導入|NodeCG#導入]]を先に済ませてください

## 導入

NodeCGのbundlesフォルダーをターミナルで開く

その後  
使用するバンドルのCodeからHTTPSのURLをコピー

![コードのクローン用URL](https://github.com/secchanu/nodecg-template/wiki/image/git_clone.png)

ダウンロード

```console
git clone コピーしたURL
```

ディレクトリの移動

```console
cd バンドル名
```

依存関係のインストール

```console
pnpm install
```

ビルド

```console
pnpm run build
```

設定ファイルの生成

```console
nodecg defaultconfig
```

nodecgフォルダー内のcfgフォルダーに`バンドル名.json`が生成されるので必要に応じて変更する

以後、[[NodeCGの実行|NodeCG#実行]]を行うことで使用できる
