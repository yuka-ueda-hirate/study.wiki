### MySQLの設定
* 環境変数の確認　`mysql --version`
* ログイン方法　`mysql -u （ユーザー名） -p` `(パスワード)`
* ユーザーの作成　` CREATE USER （ユーザー名）@localhost IDENTIFIED BY '（パスワード）';`<br>
　※管理者ユーザー：ユーザー名・パス→root
* MySQLからのログアウト　`quit`
* データベース（スキーマ）の作成　` CREATE DATABASE (データベース名) DEFAULT CHARACTER SET utf8;`<br>
   ※管理者ユーザー(root)でログインして作成
* ユーザーへのアクセス権限の付与　` GRANT ALL PRIVILEGES ON (データベース名).* TO ユーザー名@localhost IDENTIFIED BY 'パスワード';`<br>
    ※管理者ユーザー(root)でログインして作成  [GRANT権限を持つユーザを作る](https://qiita.com/ritukiii/items/afdc91e68d0cf3e0f383)