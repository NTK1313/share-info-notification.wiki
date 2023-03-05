## Welcome to the Notification wiki!

ローカルパス

`C:\Users\nnsks\github_local\python_notification`

ローカル最新化

CMDでコマンド実行
`git pull master master`
![スクリーンショット 2023-02-05 185450](https://user-images.githubusercontent.com/38352784/216812528-215f8c29-fdbd-4dc6-a115-571c13238fd6.png)

## Pythonテストの実施方法

1. 以下のテスト実行用ファイルにソースを書き込みテスト実施する。

`C:\Users\nnsks\github_local\python_notification\test.ipynb`

テストはipynbファイルをVSCodeを開いて実行する。

コード変更後は「再起動」して変更内容を反映させる。
※pythonバージョンは「3.11.0」になっていることを確認する。

![スクリーンショット 2022-11-30 191519](https://user-images.githubusercontent.com/38352784/204770772-7032015c-332f-4450-949d-95e502d0c33d.png)

2. jupyter notebookの.ipynbファイルをpythonで実行可能な.pyファイルに変換する

`jupyter nbconvert --to python XXX.ipynb`

## Herokuとの連携

GitHubはHerokuと連携しておりpushされるとHerokuにも自動的にDeployされる。

**⇒Herokuは無料枠利用ができなくなったので利用終了。**

https://dashboard.heroku.com/apps
***

## 色々まとめ


[グラフの日本語表記文字化け](https://github.com/NTK1313/share-info-notification/wiki/%E8%AB%B8%E3%80%85%E8%AA%BF%E6%9F%BB%E5%86%85%E5%AE%B9#pythongit%E4%B8%8A%E3%81%A7python%E5%AE%9F%E8%A1%8C%E3%81%97%E3%81%9F%E9%9A%9B%E3%81%AB%E3%82%B0%E3%83%A9%E3%83%95%E3%81%AE%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%81%8C%E6%96%87%E5%AD%97%E5%8C%96%E3%81%91%E3%81%99%E3%82%8B)