

```sh
$ bundle install --path vendor/bundle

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

# installを試すものの既にlibv8が入っていると怒られる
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


できた.