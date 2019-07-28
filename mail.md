https://sendgrid.com/docs/for-developers/sending-email/laravel/

```
heroku addons:add sendgrid:starter
heroku config:set MAIL_HOST=smtp.sendgrid.net
heroku config:set MAIL_USERNAME=$(heroku config:get SENDGRID_USERNAME)
heroku config:set MAIL_PASSWORD=$(heroku config:get SENDGRID_PASSWORD)
```
