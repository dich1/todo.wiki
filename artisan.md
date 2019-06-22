## migrateコマンド
### 概要
ファイルを生成し、カラムはそのファイルに追記して再度migrateコマンドを実行する

- railsのようにコマンド実行時にカラム名を指定する訳ではない

```
php artisan make:migration create_commits_table --create=commits
# カラム追記
php artisan migrate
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