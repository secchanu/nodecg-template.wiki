※[[NodeCGの導入|NodeCG#導入]]と[[NodeCG-Bundleの導入|NodeCG-Bundle#導入]]が済んでいることが前提です

## ディレクトリ構造

```plaintext
バンドル名/
  ├─schemas/ nodecgでやり取りするデータ型のjsonスキーマを入れる
  ├─src/
  │  ├─browser/
  │  │  ├─common/ #共通のコンポーネントや関数を入れる用
  │  │  ├─dashboard/ #この中の*.tsxがダッシュボードとしてビルドされる
  │  │  ├─graphics/ #この中の*.tsxがグラフィックスとしてビルドされる
  │  │  └─use-replicant.ts #Replicantを使うためのカスタムフックuseRep
  │  ├─extension/ #この中のindex.tsが拡張機能としてビルドされる
  │  └─nodecg/
  │     ├─generated/ #schemasから生成された型定義が入る
  │     ├─messages.ts #sendMessageで送られるメッセージの型定義
  │     └─replicants.ts #Replicantで送られるデータの型定義
  ├─configschema.json #バンドルの設定ファイルのjsonスキーマ
  └─package.json #"nodecg"に表示するファイル等のManifestを書く
```

## よく使うコマンド

必要パッケージのインストール

```console
pnpm install
```

追加パッケージのインストール

```console
pnpm add "パッケージ名"
```

コードを変更しながら試す（開発時用）

```console
pnpm dev
```

フォーマット（コードの整形）

```console
pnpm format
```

テスト（コードの検証）

```console
pnpm test
```

ビルド（本番用）

```console
pnpm build
```

NodeCGの実行

```console
pnpm start
```

## 参考

- [What is NodeCG? | NodeCG](https://www.nodecg.dev/ja/docs/what-is-nodecg)
- [JSON Schema - Creating your first schema](https://json-schema.org/learn/getting-started-step-by-step)
- [React Reference Overview – React](https://react.dev/reference/react)
