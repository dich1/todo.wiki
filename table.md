## テーブル
```
# todoの事をコミットと呼ぶ
commits
  id int
  content text
  group_id int
  user_id int
  status int 1
  created timestamp
  modified timestamp

commit_groups
  id 
  user_id
  commit_id
  limit date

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
- ユーザーに紐付くコミットはcommit_groupsから紐付くcommitを抽出する
  - commitだけで管理するとクエリの検索対象が大きくなるため