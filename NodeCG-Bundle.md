※[[NodeCGの導入|NodeCG#導入]]を先に済ませてください

## 導入

NodeCGのbundlesフォルダーをターミナルで開く
（Windows: bundlesフォルダーを右クリックして`ターミナルで開く`を選択）  
（Mac: bundlesフォルダーを右クリックして`フォルダに新規ターミナル`を選択）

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
pnpm build
```

設定ファイルの生成

```console
pnpm dlx nodecg-cli defaultconfig
```

nodecgフォルダー内のcfgフォルダーに`バンドル名.json`が生成されるので必要に応じて変更する

以後、[[NodeCGの実行|NodeCG#実行]]を行うことで使用できる

## 最終的なディレクトリ構造

```plaintext
nodecg/
├ bundles/
│ ├ バンドル名/
│ │ ├ node_modules/
│ │ ├ src/
│ │ ├ package.json
│ │ ├ README.md
│ │ ├ ...
│ ├ ...
├ cfg/
│ ├ nodecg.json
│ ├ バンドル名.json
├ package.json
├ ...
```
