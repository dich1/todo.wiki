# relation系
https://moripro.net/laravel-hasmany-belongsto/  
https://laraweb.net/knowledge/3387/

# Create系
## 1対多のrelationテーブルの多テーブルへの同時登録実装方法
### フロー
- fillable指定
- 「多」モデルのインスタンス生成
- save()による保存

### 前提条件
- 「1」となるテーブル、モデルが存在する
- 「多」となるテーブル、モデルが存在する

### fillable指定
- Model
  - 「1」のモデルの中で指定する

### 「多」モデルのインスタンス生成
- Controller
  - 「多」モデルを生成する
  - 「多」のモデルに保存したいパラメーターをセットする
  - $「1」->「多」とアクセスし、「多」のパラーメーターをセットしたインスタンス変数をsaveメソッドの引数にセットする


### 参考URL
https://readouble.com/laravel/5.7/ja/eloquent-relationships.html#the-save-method
https://laraweb.net/practice/4369/  
https://nextat.co.jp/staff/archives/200

## insert直後のid取得方法
https://leben.mobi/blog/laravel_lastinsertid/php/

# Read系
# Update系
https://awesome-linus.com/2019/07/03/laravel-upsert/

# Delete系
https://laravel10.wordpress.com/2015/03/27/%E5%88%9D%E3%82%81%E3%81%A6%E3%81%AElaravel-5-31-relationships/

# Heroku系
https://casualdevelopers.com/tech-tips/how-to-make-both-staging-and-production-environments-and-deploy-to-both/

## db接続
```
heroku config | grep CLEARDB_DATABASE_URL

CLEARDB_DATABASE_URL:         mysql:/AAAAAAAAAAAAA:BBBBBBBBB@us-cdbr-east-05.cleardb.net/heroku_CCCCCCCCCCC?reconnect=true
CLEARDB_DATABASE_URL: mysql://bef4ee7a2245b4:30f9876b@us-cdbr-iron-east-02.cleardb.net/heroku_e2100ec90a0c040?reconnect=true

mysql -u  bef4ee7a2245b4 -p30f9876b -h us-cdbr-iron-east-02.cleardb.net heroku_e2100ec90a0c040
```
http://j-caw.co.jp/blog/?p=1276

## 独自ドメイン設定
https://qiita.com/kenjikatooo/items/07c3d911210a4ca96781
https://qiita.com/kenjikatooo/items/279da72adddc2904179e
https://qiita.com/ozin/items/62bc7ef1dd3c827177fb
https://qiita.com/matcham/items/c0dbe7310f8d4d1dfa00
```
heroku domains:add www.commmmit.site
heroku domains:wait www.commmmit.site
heroku addons:create pointdns:developer
heroku domains:add commmmit.site
```
```
$ heroku domains:add www.commmmit.site
Adding www.commmmit.site to ⬢ todo-54321... done
 ▸    Configure your app's DNS provider to point to the DNS Target philosophical-maiasaura-aop6psdn7pptzu0cuqf0y9gi.herokudns.com.
 ▸    For help, see https://devcenter.heroku.com/articles/custom-domains

The domain www.commmmit.site has been enqueued for addition
 ▸    Run heroku domains:wait 'www.commmmit.site' to wait for completion
```
```
$ heroku domains:wait www.commmmit.site
Waiting for www.commmmit.site... done
```