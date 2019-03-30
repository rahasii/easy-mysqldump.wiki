Welcome to the easy-mysqldump wiki!

ツールの目的
* mysqldumpを楽ちんにする

できること
* dumpファイルの名前を自動でつけてくれる
* すべてのテーブルのdumpを取る
* 設定ファイルで指定した一部のテーブルのdumpを取る
* 設定ファイルを作成する

実行方法
* すべてのテーブルのdumpを取る 
* * - $ php mysqldump.php all

* 設定ファイルで指定した一部のテーブルのdumpを取る 
* *  $ php mysqldump.php partial [設定ファイルの名前]

* 設定ファイルを作成する 
* *  $php partial.php [テーブル名をmysqlのlike検索するキーワード ex %m_%] [設定ファイルの名前]
