### bundle exec rails consoleでエラーを吐く

```sh
# エラーログ
$ bundle exec rails c
...
require': cannot load such file -- bundler/setup (LoadError)
...
```

このページを見る.   

[bundle exec rails console ができない, `require': cannot load such file -- bundler/setup (LoadError) の解決方法](http://qiita.com/ynii/items/720b149dead8736deb83)

bundlerのバージョンが大切だそうです.  
どうやらbundler 1.11.Xとは相性が悪いらしく,  
bundler 1.10.Xを使用する方が良いとのこと.  

対処法は上記のページを参照.  

