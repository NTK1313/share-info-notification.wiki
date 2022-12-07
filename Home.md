## Welcome to the Notification wiki!

ローカルパス

`C:\Users\nnsks\github_local\python_notification`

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

https://dashboard.heroku.com/apps
***

