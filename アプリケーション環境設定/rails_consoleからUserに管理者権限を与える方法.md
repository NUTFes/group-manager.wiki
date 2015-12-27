### やりたいこと
自分のアカウント(一般ユーザ)に管理者権限/マネージャ権限を与えたい.  

---

### まず, ユーザ登録
`bundle exec rails s`でサーバ起動,  
`localhost:3000`からユーザ登録を行う.  
この時生成されるユーザは一般ユーザ.  

### terminalから一般ユーザに管理者権限を与える
`bundle exec rails c`でRails Consoleを起動.   

```
# 自分のアカウントのユーザ権限を確認する
User.where(email: "youraddress@sample.com").first.role_id
=> 3  # 1: 管理者, 2:マネージャ, 3:一般

# 権限設定は以下のファイルで確認
vim(subl) group_manager/app/models/ability.rb 
```

一般ユーザから管理者ユーザに変更する
```
# ユーザの権限を変更
user = User.where(email: "youraddress@sample.com").first
user.role_id=1
user.save

# 自分のアカウントのユーザ権限を確認する
User.where(email: "youraddress@sample.com").first.role_id
=> 1  
```

`bundle exec rails s`でサーバ起動,  
`localhost:3000`からユーザ登録を行う.  

ログイン後, 管理者用ページのリンクが表示されていればOK.  
