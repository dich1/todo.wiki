## 概要
https://todo-54321.herokuapp.com  
TODOを1グループ20個単位で管理できるサイト

ログインするとユーザーが使えるようになる

## 画面
| 論理名 | 物理名 |
----|---- 
| コミット | single.html |
| マイページ | mypage.html |
| 新規作成 | create.html |
| 編集 | edit.html |
| ログイン | login.html |
| 新しいパスワード発行 | password-reset-complete.html |
| 登録が完了 | signup-complete.html |
| 新規登録確認 | signup-confirmation.html |
| 新規登録 | signup.html |
| 新しいパスワード発行 | password-reset.html |

## 機能
### 第1階層が画面
- 10
### 第2階層が機能
- 9 (画面で重複している部分は省く)

- コミット
  - [x] ログイン
  - [x] 新規登録
  - [ ] コミット一覧
  - [ ] コミット編集
  - [ ] コミットステータス更新
  - [ ] コミット期限更新

- マイページ
  - [x] ユーザー情報更新
  - [ ] コミット一覧
  - [ ] コミット登録

- 新規作成
  - [ ] コミット登録

- 編集
  - [ ] コミット一覧
  - [ ] コミット削除
  - [ ] コミット更新

- ログイン
  - [x] ログイン

- 新しいパスワード発行
  - [x] ログイン

- 登録が完了
  - [x] ログイン

- 新規登録確認
  - [x] ユーザー登録

- 新規登録
  - [x] ユーザー登録

- 新しいパスワード発行
  - [x] パスワードリセット


## テーブル
```
# todoの事をコミットと呼ぶ
commits
  id int
  content text
  group_id int
  user_id int
  limit date
  status int 1
  created timestamp
  modified timestamp

commit_groups
  id 
  user_id
  commit_id

users
  id                bigint(20) unsigned NO   PRI NULL    auto_increment
  name              varchar(191)        NO       NULL
  email             varchar(191)        NO   UNI NULL
  email_verified_at timestamp           YES      NULL
  password          varchar(191)        NO       NULL
  remember_token    varchar(100)        YES      NULL
  created_at        timestamp           YES      NULL
  updated_at        timestamp

password_resets
  email      varchar(191) NO   MUL NULL
  token      varchar(191) NO       NULL
  created_at timestamp    YES      NULL

```
- ユーザーに紐付くコミットはcommit_groupsをから紐付くcommitを抽出する
  - commitだけで管理するとクエリの検索対象が大きくなるため