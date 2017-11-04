### エラー
[セットアップ](https://github.com/NUTFes/group-manager/blob/develop/docs/setup.md)に従って環境構築をして行ったが、`bundle exec rake db:seed_fu`でエラー

### ログ
```
% bundle exec rake db:seed_fu                 
                                                                               
== Seed from /Users/you_mac/workspace/group-manager/db/fixtures/config_user_permission.rb
 - ConfigUserPermission {:id=>1, :form_name=>"参加団体", :panel_partial=>"panel_group"}
 - ConfigUserPermission {:id=>2, :form_name=>"副代表", :panel_partial=>"panel_sub_rep"}
 - ConfigUserPermission {:id=>3, :form_name=>"物品貸出", :panel_partial=>"panel_rental_order"}
 - ConfigUserPermission {:id=>4, :form_name=>"使用電力", :panel_partial=>"panel_power_order"}
 - ConfigUserPermission {:id=>5, :form_name=>"実施場所", :panel_partial=>"panel_place_order"}
 - ConfigUserPermission {:id=>6, :form_name=>"ステージ利用", :panel_partial=>"panel_stage_order"}
 - ConfigUserPermission {:id=>7, :form_name=>"従業員登録", :panel_partial=>"panel_employee"}
 - ConfigUserPermission {:id=>8, :form_name=>"販売食品登録", :panel_partial=>"panel_food_product"}
 - ConfigUserPermission {:id=>9, :form_name=>"購入リスト登録", :panel_partial=>"panel_purchase_list"}
2017-11-04 02:56:52.833 JST [60030] ERROR:  column "increment_by" does not exist at character 103
2017-11-04 02:56:52.833 JST [60030] STATEMENT:              SELECT setval('public.config_user_permissions_id_seq', (SELECT GREATEST(MAX("id")+(SELECT increment_by FROM public.config_user_permissions_id_seq), (SELECT min_value FROM public.config_user_permissions_id_seq)) FROM "config_user_permissions"), false)
rake aborted!
ActiveRecord::StatementInvalid: PG::UndefinedColumn: ERROR:  column "increment_by" does not exist
LINE 1: ...sions_id_seq', (SELECT GREATEST(MAX("id")+(SELECT increment_...
                                                             ^
:             SELECT setval('public.config_user_permissions_id_seq', (SELECT GREATEST(MAX("id")+(SELECT increment_by FROM public.config_user_permissions_id_seq), (SELECT min_value FROM public.config_user_permissions_id_seq)) FROM "config_user_permissions"), false)
/Library/Ruby/Gems/2.0.0/gems/seed-fu-2.3.5/lib/seed-fu/runner.rb:46:in `eval'
/Library/Ruby/Gems/2.0.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql/database_statements.rb:155:in `block in execute'
(略)
/usr/local/bin/bundle:23:in `<main>'
Tasks: TOP => db:seed_fu
(See full trace by running task with --trace)
```

### 参考
[PostgreSQL 10 : Each sequence does not have `increment_by` column, need to use `pg_sequences`](https://github.com/rails/rails/issues/28780)
- PostgreSQLのバージョンが10だとこのエラーが出るっぽい

### 解決方法
- PostgreSQLのバージョン確認 `postgres --version`
- もしバージョンが10.xなら、9.6をインストールし直す
- [Macで複数のバージョンのPostgresqlを共存させる](http://www.ohmyenter.com/multiple-postgresql-versions-on-mac/)
- `initdb`からやり直す