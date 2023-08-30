※[[Home]]に記載されているインストールが必要なものを先に準備してください

## 導入

NodeCG 用の空フォルダーを作成する

上で作成したフォルダーをターミナルで開く  
（Windows11: 上で作ったフォルダーを右クリックして`ターミナルで開く`を選択）  
（Windows: エクスプローラーで上で作ったフォルダーを開いてアドレスバーに`cmd`と入力して Enter）  
（Mac: 上で作ったフォルダーを右クリックして`フォルダにに新規ターミナル`を選択）

ターミナル上で

```shell
npm install -g nodecg-cli
```

```shell
nodecg setup --update
```

を実行

`NodeCG (バージョン名) installed` と表示されたらインストール完了

## 実行

NodeCG フォルダーををターミナルで開く

ターミナル上で

```shell
nodecg start
```

表示された URL(デフォルトだと[http://localhost:9090](http://localhost:9090))をブラウザで開くと操作パネルが表示される
