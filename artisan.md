## routing確認コマンド
```
php artisan route:list
```
## migrateコマンド
### 概要
ファイルを生成し、カラムはそのファイルに追記して再度migrateコマンドを実行する

- modelはrailsのようにコマンド実行時にカラム名を指定する訳ではない
- scaffoldはデフォルトではない
```
php artisan make:migration create_commits_table --create=commits
# カラム追記
php artisan migrate
```
- 読み込み直し
```
php artisan migrate:fresh
```
## makeコマンド
### model
```
php artisan make:model Commit
```
### controller
```
php artisan make:controller CommitsController
```

### scaffold
```
php artisan make:scaffold Commit --schema="user_id:integer:unsigned, group_id:integer:unsigned, limit:date, status:boolean:default(false)"
php artisan make:scaffold CommitGroup --schema="commit_id:integer:unsigned, user_id:integer:unsigned, content:string priority:integer:unsigned"
```