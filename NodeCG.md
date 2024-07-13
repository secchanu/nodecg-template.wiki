※[[Homeに記載されているインストールが必要なもの|Home#インストールが必要なもの]]を先に準備してください

## 導入

※2回目以降は [実行](#実行) からでOK

NodeCG用の空フォルダーを作成する

上で作成したフォルダーをターミナルで開く  
（Windows: 上で作ったフォルダーを右クリックして`ターミナルで開く`を選択）  
（Mac: 上で作ったフォルダーを右クリックして`フォルダに新規ターミナル`を選択）

ターミナル上で

```console
pnpm dlx nodecg-cli setup --update
```

を実行

しばらく待って `NodeCG (バージョン名) installed to インストール先` と表示されたらインストール完了

## 実行

NodeCGフォルダーををターミナルで開く

ターミナル上で

```console
pnpm dlx nodecg-cli start
```

表示されたURL(デフォルトだと[http://localhost:9090](http://localhost:9090))をブラウザで開くと操作パネルが表示される
