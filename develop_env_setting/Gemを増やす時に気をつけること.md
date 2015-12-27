
### 結論
``bundle install``をする時は必ず, 
``bundle install --frozen``で実行すること.  


### ちょっと待って, そのbundle install大丈夫?!
グループ開発でgemを増やす時に気をつけること.  
それは, Gemfile.lockが書き換わること!!!  

### Gem を追加する時の注意点

[ちょっと待った!Railsでgitリポジトリから除外すべきでないファイル:Gemfile.lockとdb/schema.rb](http://techracho.bpsinc.jp/hachi8833/2014_02_07/15390),  
[BUNDLED WITH で Gemfile.lock が更新されてしまう件](http://qiita.com/suu_g/items/2b1630b8015d51c5292e)をみると  

Gemを増やし, ``bundle install``した時に変更されるのは以下の3つ
```
Gemfile         #インストールするgemのリスト
Gemfile.lock    #インストールしているgemのスナップショットや依存関係を記録
/vendor/bundle  #gemインストール先フォルダ
```

``bundle install``で実際に読み込まれるのは,   
``Gemfile``ではなく``Gemfile.lock``らしい.  

``Gemfile.lock``では, installに使用された``bundler``のversionを記録する  
``BUNDLED WITH``セクションがある.    

このセクションは``bundle install``や``bundle update``を行うと値が変わる.  

チームで開発を行っている場合, ここが変わると  
他のチームの全員の環境でCONFLICTが起きる.  

なおかつ, 場合によっては本番環境が壊れる場合があるそうなので, 
注意が必要である.  

### .gitignoreで無視すべきではない理由
衝突が面倒臭いファイルは``.gitignore``で無視すればいいのだが,  
``Gemfile.lock``はそうもいかない.  

前述の通り, ``Gemfile.lock``はインストールしているgemの  
スナップショットや依存関係を記録している. 
チーム全員が同じバージョンでgemを利用できるのは``Gemfile.lock``のおかげ.  

そのため, ``.gitignore``に追加することは避けたい.  

### 対処法
``bundle install --frozen``を使用することで, ``BUNDLED WITH``を変えることなく,``bundle install``が実行できる.  


