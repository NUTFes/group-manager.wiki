  
### 実行環境
OS X El Capitan 10.11.3  
bundler 1.11.2  
Gemfile (BUNDLE WITH 1.10.5)  
 - libv8 '3.16.14.7'  
 - therubyracer '0.12.2'   

## 要約
OS XをEl Capitanにあげてから``bundle install``がうまく通らない状態になった.  
Gemfile, Gemfile.lockを編集し, ``bundle install libv8``を入力することで解消.  

```
# Gemfile
# libv8を追加, therubyracerをversion指定
gem 'libv8', '3.16.14.13'   # 追加
gem 'therubyracer', '~>0.12.2' # バージョン指定を追加

# Gemfile.lock
libv8 (3.16.14.13)
```

```sh 
$ rm -rf vendor/bundle 
$ bundle install --path vendor/bundle --jobs=4
$ bundle update libv8
```
これで問題なく動作する.  

ちなみに...  
下記を参照してほしいが, ``libv8``と``therubyracer``はOSに依存する.  
人によって環境は異なるので, 個人で編集したGemfile, Gemfile.lock は  
 **NUTFes repositoryにpush しないこと!!!**  

---

## 原因
Javascriptエンジン``libv8``とそのRubyラッパー``therubyracer``がOSのversionに依存することが原因だった模様. 

[OS × libv8対応表](http://ogawadaiki.com/blog/bundle-installがうまくいかない？el-capitanでのlibv8とtherubyracerのインスト/)  
[依存の詳しい話](http://d.hatena.ne.jp/suu-g/20121222/1356189597)  
 
以下のページを参考に``libv8``のバージョンを上げることで解消した.  
様々なパターンのエラーログが出るようなので, 下記1つ目のエラーログを参照してほしい.  

[OS X El Capitanでlibv8 / therubyracerのbundle installに失敗する問題の解決](http://qiita.com/ganta/items/53f616b48e94d989952f)  
[bundle install / update: libv8 (therubyracer) installation fails (with native extensions)](http://stackoverflow.com/questions/8126465/bundle-install-update-libv8-therubyracer-installation-fails-with-native-ex/16573918)  

```sh
# エラーログ
$ bundle install --path vendor/bundle --jobs=5
Fetching git://github.com/activeadmin/activeadmin.git
Fetching gem metadata from https://rubygems.org/...........
Fetching version metadata from https://rubygems.org/...
Fetching dependency metadata from https://rubygems.org/..
Resolving dependencies....
Using rake 10.4.2
Installing i18n 0.7.0
Installing json 1.8.2 with native extensions
Installing minitest 5.5.1
Installing thread_safe 0.3.5
Installing builder 3.2.2
Installing erubis 2.7.0
Installing mini_portile 0.6.2
Installing rack 1.6.0
Installing mime-types 2.4.3
Installing sass 3.4.13
Installing thor 0.19.1
Installing coffee-script-source 1.9.1
Installing execjs 2.4.0
Installing formtastic_i18n 0.2.0
Installing arel 6.0.0
Using bundler 1.11.2
Installing hike 1.2.3
Installing multi_json 1.11.0
Installing tilt 1.4.1
Installing bcrypt 3.1.10 with native extensions
Installing debug_inspector 0.0.2 with native extensions
Installing columnize 0.9.0
Installing cancancan 1.10.1
Installing coderay 1.1.0
Installing commonjs 0.2.7
Installing orm_adapter 0.5.0
Installing devise-i18n 0.12.0
Installing libv8 3.16.14.7 with native extensions
Installing method_source 0.8.2
Installing newrelic_rpm 3.12.0.288
Installing pg 0.18.1 with native extensions
Installing slop 3.6.0
Installing yard 0.8.7.6
Using rdoc 4.2.0
Installing ref 1.0.5
Installing spring 1.3.3
Installing validates_email_format_of 1.6.3
Installing tzinfo 1.2.2
Installing nokogiri 1.6.6.2 with native extensions
Installing rack-test 0.6.3
Installing warden 1.2.3
Installing mail 2.6.3
Installing bourbon 4.2.1
Installing coffee-script 2.3.0
Installing uglifier 2.7.1
Installing sprockets 2.12.3
Installing binding_of_caller 0.7.2 with native extensions
Installing byebug 4.0.3 with native extensions
Installing less 2.6.0
Installing pry 0.10.3
Installing sdoc 0.4.1
Installing therubyracer 0.12.2 with native extensions
Installing activesupport 4.2.1
Installing loofah 2.0.1
Installing pry-byebug 3.1.0
Installing pry-doc 0.8.0
Installing pry-rails 0.3.4
Installing pry-stack_explorer 0.4.9.2
Installing rails-deprecated_sanitizer 1.0.3
Installing globalid 0.3.3
Installing arbre 1.0.3
Installing activemodel 4.2.1
Installing jbuilder 2.2.12
Installing rails-html-sanitizer 1.0.2
Installing rails-dom-testing 1.0.6
Installing activejob 4.2.1
Installing activerecord 4.2.1
Installing actionview 4.2.1
Installing polyamorous 1.1.0
Installing seed-fu 2.3.5
Installing actionpack 4.2.1
Installing actionmailer 4.2.1
Installing railties 4.2.1
Installing formtastic 3.1.3
Installing has_scope 0.6.0
Installing kaminari 0.16.3
Installing sprockets-rails 2.2.4
Installing ransack 1.6.4
Installing less-rails 2.7.0
Installing simple_form 3.1.0
Installing coffee-rails 4.1.0
Installing responders 2.1.0
Installing jquery-rails 4.0.3
Installing jquery-ui-rails 5.0.3
Installing rails 4.2.1
Installing sass-rails 5.0.1
Installing web-console 2.1.2
Installing turbolinks 2.5.3
Installing inherited_resources 1.6.0
Installing devise 3.4.1
Installing twitter-bootstrap-rails 3.2.0
Using activeadmin 1.0.0.pre1 from git://github.com/activeadmin/activeadmin.git (at master@078f234)
Bundle complete! 27 Gemfile dependencies, 93 gems now installed.
Bundled gems are installed into ./vendor/bundle.
Post-install message from twitter-bootstrap-rails:
Important: You may need to add a javascript runtime to your Gemfile in order for bootstrap's LESS files to compile to CSS.



**********************************************

ExecJS supports these runtimes:

therubyracer - Google V8 embedded within Ruby

therubyrhino - Mozilla Rhino embedded within JRuby

Node.js

Apple JavaScriptCore - Included with Mac OS X

Microsoft Windows Script Host (JScript)

**********************************************
```

Gemfile, Gemfile.lockを変更

```
# Gemfile
# libv8を追加, therubyracerをversion指定
gem 'libv8', '3.16.14.13'
gem 'therubyracer', '~>0.12.2'

# Gemfile.lock
# libv8 (3.16.14.13)
```

```sh
# 既にbundle install済みの場合は, 一度gemを消す
$ rm -rf vendor/bundle

# installを試すもののlibv8が入っていると怒られる
$ bundle install --path vendor/bundle
Fetching git://github.com/activeadmin/activeadmin.git
Fetching gem metadata from https://rubygems.org/...........
Fetching version metadata from https://rubygems.org/...
Fetching dependency metadata from https://rubygems.org/..
You have requested:
  libv8 = 3.16.14.13

The bundle currently has libv8 locked at 3.16.14.7.
Try running `bundle update libv8`

If you are updating multiple gems in your Gemfile at once,
try passing them all to `bundle update`

# libv8をupdateする
$ bundle update libv8
Fetching gem metadata from https://rubygems.org/...........
Fetching version metadata from https://rubygems.org/...
Fetching dependency metadata from https://rubygems.org/..
Resolving dependencies....
Using rake 10.4.2
Using i18n 0.7.0
Using json 1.8.2
Using minitest 5.5.1
Using thread_safe 0.3.5
Using builder 3.2.2
Using erubis 2.7.0
Using mini_portile 0.6.2
Using rack 1.6.0
Using mime-types 2.4.3
Using sass 3.4.13
Using thor 0.19.1
Using coffee-script-source 1.9.1
Using execjs 2.4.0
Using formtastic_i18n 0.2.0
Using arel 6.0.0
Using bundler 1.11.2
Using hike 1.2.3
Using multi_json 1.11.0
Using tilt 1.4.1
Using bcrypt 3.1.10
Using debug_inspector 0.0.2
Using columnize 0.9.0
Using cancancan 1.10.1
Using commonjs 0.2.7
Using orm_adapter 0.5.0
Using devise-i18n 0.12.0
Using libv8 3.16.14.13 (was 3.16.14.7)
Using newrelic_rpm 3.12.0.288
Installing pg 0.18.1 with native extensions
Using rdoc 4.2.0
Installing ref 1.0.5
Installing spring 1.3.3
Installing validates_email_format_of 1.6.3
Installing tzinfo 1.2.2
Installing nokogiri 1.6.6.2 with native extensions
Installing rack-test 0.6.3
Installing warden 1.2.3
Installing mail 2.6.3
Installing bourbon 4.2.1
Installing coffee-script 2.3.0
Installing uglifier 2.7.1
Installing sprockets 2.12.3
Installing binding_of_caller 0.7.2 with native extensions
Installing byebug 4.0.3 with native extensions
Installing less 2.6.0
Installing sdoc 0.4.1
Installing therubyracer 0.12.2 with native extensions
Installing activesupport 4.2.1
Installing loofah 2.0.1
Installing rails-deprecated_sanitizer 1.0.3
Installing globalid 0.3.3
Installing arbre 1.0.3
Installing activemodel 4.2.1
Installing jbuilder 2.2.12
Installing rails-html-sanitizer 1.0.2
Installing rails-dom-testing 1.0.6
Installing activejob 4.2.1
Installing activerecord 4.2.1
Installing actionview 4.2.1
Installing polyamorous 1.1.0
Installing seed-fu 2.3.5
Installing actionpack 4.2.1
Installing actionmailer 4.2.1
Installing railties 4.2.1
Installing formtastic 3.1.3
Installing has_scope 0.6.0
Installing kaminari 0.16.3
Installing sprockets-rails 2.2.4
Installing ransack 1.6.4
Installing less-rails 2.7.0
Installing simple_form 3.1.0
Installing coffee-rails 4.1.0
Installing responders 2.1.0
Installing jquery-rails 4.0.3
Installing jquery-ui-rails 5.0.3
Installing rails 4.2.1
Installing sass-rails 5.0.1
Installing web-console 2.1.2
Installing turbolinks 2.5.3
Installing inherited_resources 1.6.0
Installing devise 3.4.1
Installing twitter-bootstrap-rails 3.2.0
Using activeadmin 1.0.0.pre1 from git://github.com/activeadmin/activeadmin.git (at master@078f234)
Bundle updated!

```

この後, ``bundle exec rails s``でサーバ起動.  