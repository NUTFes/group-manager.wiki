## 導入の意図
CUIが使えない, CUIの設定が面倒, CUIでRailsとかデバックしんどい.  
そんなあなたのために手順書を書く.  
とは言えど, 設定の段階で少しCUIがでてくる.   

## 設定環境
今回は, mac(el capitan)を使って環境設定を行う.   
RubyMineは8.0.3.   

## 有料のIDEを使って開発を行う前に
[jet brains:RubyMine](https://www.jetbrains.com/student/)に行き, 学生ライセンスを取得する.  
stnメールアドレスを入力することで認証が通る.   
何度かのメールのやり取りの後, jet brainsアカウントを取得する.   
その後, RubyMineをダウンロード.   

## RubyMineを起動しリポジトリをクローン
RubyMineを起動すると, アカウントを聞かれるので先ほど取得したアカウントを入力.  
その後,``welcome to RubyMine``と言うウィンドウが開かれる.  
ここで, ``Check out from Version Control``から``Github``を選ぶ.  
ログインして, ``https://github.com/NUTFes/group-manager.git``を選択しOK.  
必要があれば保存先のディレクトリを指定.  
これで``git clone``が行われる.  

## RubyMineでgroup-managerを動かすまで
RubyMineを起動すると, 速攻で怒られる.  
これは,   
 1. Gemが足りない  
 2. Databaseの設定が行えていない  
ことによるお説教.  

### Gemをインストール
まず, Gemの問題から解消していく.  
``ツールバーの[Tools]タブ-> Bundler -> install``の順で選択する.  
``Run with sudo``にチェックして, ``--path vendor/bundle``と入力しOK.  
おそらくEl Capitanの人はここで怒られる.  

```
Make sure that `gem install libv8 -v '3.16.14.7'` succeeds before bundling.
```  

こんな感じのエラーが出たら, 
```
# CUI railsapp_home以下で入力
bundle update libv8

# IDE上
Tools -> Bundler -> update
```
を叩く. 私の環境ではこれを打つと動いた.  
これで動かなければ[ここのページ](http://qiita.com/ganta/items/53f616b48e94d989952f)を参考にする.  

### DBの設定  
Toolバーの[View]タブ -> Tool Windows -> Databaseでデータベースウィンドを開く.  
データベースウィンドの左上の``+``をクリックして``import from sources``を選択.  
左サイドバー:``Imported Data Sources``のうち, Rails group-manager:developmentを選択.  
以下を入力.  

```
User: group_manager
Password: 過去に自分が作ったPostgresqlのユーザーパスワード
```
これでOK.  

 試しに``Run(Ctrl+r)``でdevelop環境のサーバーを実行し,  
ブラウザで``localhost:3000``を起動.  
これで動作するはずである.  