## sendgrit
https://sendgrid.com/docs/for-developers/sending-email/laravel/

```
heroku addons:add sendgrid:starter
heroku config:set MAIL_HOST=smtp.sendgrid.net
heroku config:set MAIL_USERNAME=$(heroku config:get SENDGRID_USERNAME)
heroku config:set MAIL_PASSWORD=$(heroku config:get SENDGRID_PASSWORD)
```

## 文言
https://www.ravness.com/2018/07/laravelmail/
https://note.mu/koushikagawa/n/n857ae116f244
https://it-kunip.site/php/reset-password/
https://qiita.com/usaginooheso/items/9d61361d449a521a5854

```
php artisan make:notification CustomResetPassword
php artisan vendor:publish --tag=laravel-notifications
```

テスト用
```
Route::get('mail', function () {
    return (new App\Notifications\CustomResetPassword('トークン'))
                ->toMail('宛先');
});
```
https://www.ravness.com/2018/07/laravelmail/
https://note.mu/koushikagawa/n/n857ae116f244
https://it-kunip.site/php/reset-password/
https://qiita.com/usaginooheso/items/9d61361d449a521a5854

php artisan make:notification CustomResetPassword
php artisan vendor:publish --tag=laravel-notifications

テスト用
```
Route::get('mail', function () {
    return (new App\Notifications\CustomResetPassword('トークン'))
                ->toMail('宛先');
});
```
