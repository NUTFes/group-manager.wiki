``localhost:3000``に繋いだ時, 以下のエラーが出た.  

```sh
$ bundle exec rails s
```

```
# ブラウザ
localhost:3000 に接続

# エラー
could not connect to server: No such file or directory Is the server running locally and accepting connections on Unix domain socket "/tmp/.s.PGSQL.5432"? 
```

対処法

```sh
# 入力前にCtrl-cでサーバを落とす
$ rm /usr/local/var/postgres/postmaster.pid
```
このサーバを起動.  
