## ディレクトリ構成

サーバ関連のスクリプト

`C:\Users\nnsks\github_local\share_info_notification\src\javascript\express-api\route`

サーバ

`C:\Users\nnsks\github_local\share_info_notification\src\javascript\express-api\server.js`


## Node.jsサーバの起動方法

サーバ起動

`node server.js`

サーバ常時起動

`forever start server.js`

サーバ常時起動停止

`forever stop server.js`

VSCodeからサーバ起動

![サーバ起動](https://user-images.githubusercontent.com/38352784/225250948-ab7175f3-3235-414e-be74-628819ae3ef9.png)

## Tips

**Javascriptデバッグ方法**

Vscodeにて対象ソースにブレークポイントを貼り、以下を押下

![debug](https://user-images.githubusercontent.com/38352784/222967217-8d9a5372-6176-497e-8a9d-298d34877f47.png)

**ブラウザ上でデバッグ実行（HTML、Javascriptどちらも確認可能）**

ブラウザで「F12」を押下して開発者画面を起動する。

以下のようにブレークポイントを貼り画面を押下してイベントを実行する。

![debug_2](https://user-images.githubusercontent.com/38352784/222967483-ab7f3a62-1c8e-41d3-9a29-c26532379616.png)

## 参考URL

foreverコマンドについて

https://www.sejuku.net/blog/81363

APIサーバの作り方

https://qiita.com/ngmr_mo/items/73cc7160d002a4989416

CORSエラーについて【初心者用】

https://qiita.com/rahydyn/items/e9ed2480e0e649313c04