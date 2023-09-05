※[[Homeに記載されているインストールが必要なもの|Home#インストールが必要なもの]]を先に準備してください

## 導入

NodeCG用の空フォルダーを作成する

上で作成したフォルダーをターミナルで開く  
（Windows11: 上で作ったフォルダーを右クリックして`ターミナルで開く`を選択）  
（Windows: エクスプローラーで上で作ったフォルダーを開いてアドレスバーに`cmd`と入力してEnter）  
（Mac: 上で作ったフォルダーを右クリックして`フォルダにに新規ターミナル`を選択）

ターミナル上で

```console
npm install -g nodecg-cli
```

```console
nodecg setup --update
```

を実行

`NodeCG (バージョン名) installed` と表示されたらインストール完了

## 実行

NodeCGフォルダーををターミナルで開く

ターミナル上で

```console
nodecg start
```

表示されたURL(デフォルトだと[http://localhost:9090](http://localhost:9090))をブラウザで開くと操作パネルが表示される
