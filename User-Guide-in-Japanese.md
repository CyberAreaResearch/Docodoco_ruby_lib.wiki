どこどこJP　Ruby ライブラリ
====================
Rubyを使用して簡単にどこどこJP判定値にアクセスするためのクラスライブラリです。 

### 動作環境
このライブラリは ruby 1.8.5 および ruby 2.1.5 で動作確認をしています。

### 履歴
|version|日付|詳細|
|---|----|---|
|1.0.0|2011/8/29|公開|
|1.1.0|2014/11/25|修正|

コンストラクタ、インスタンス変数、メソッド
--------
### コンストラクタ
* `DocodocoJP( string $key1, string key2 )`
`$key1`：APIキー1
`$key2`：APIキー2
どこどこJPオブジェクトのインスタンスを生成し、与えられたAPIキーでユーザー認証を行います。
　
下記の場合は例外を発生します。
　・ユーザー認証に失敗した場合
　・APIサーバーからの応答が無いなど、APIが使用不可能であると考えられる場合

### インスタンス変数
|プロパティ|型|説明|
|---|----|---|
|`apikey1`|protected string|APIキー1|
|`apikey2`|protected string|APIキー2|
|`targetIP`|protected string|検索対象とするIPアドレス|
|`charset`|protected string|検索結果出力の文字コード|
|`hashResult`|protected hash|検索結果<br>（ハッシュのキーはREST出力のリターンパラメータに準じる）|
|`hashStatus`|protected hash|検索結果のステータス<br>　`code`:ステータスコード<br>　`message`:ステータス文字列|

### メソッド
|メソッド名（引数）|戻り値|説明|
|---|----|---|
|`SetKey1( string $key1 )`|boolean 成否|APIキー1を指定する|
|`SetKey2( string $key2 )`|boolean 成否|APIキー2を指定する|
|`SetIP( string $ip )`|boolean 成否|検索対象のIPアドレスを指定する|
|`charset( string $charset )`|boolean 成否|検索結果出力の文字コードを指定する<br>　`$character`:`JIS|Shift_JIS|EUC-JP|UTF-8`|
|`GetAttribute( )`|hash 属性値|どこどこJPに問い合わせを行い、属性値をハッシュで返す|
|`GetHash()`|hash 属性値|直前の属性値をハッシュで返す|
|`GetArray()`|hash 属性値|直前の属性値をハッシュで返す<br>（ `Gethash()`メソッドと同じ ）|
|`GetStatus()`|hash ステータス|直前の検索結果ステータスをハッシュで返す|

使用例
--------
### IPアドレスを検索し属性値を配列で受け取る

```Ruby
require 'docodocoJP.rb'
 
obj = DocodocoJP.new( "APIキー1", "APIキー2" )    // objは任意の変数名
obj.SetIP( "210.251.250.30" )
hashResult = obj.GetAttribute()
 
puts hashResult['OrgName']
```

### 属性値をShift_JISの配列で受け取る

```Ruby
require 'docodocoJP.rb'
 
obj = DocodocoJP.new( "APIキー1", "APIキー2" )
obj.SetIP( "210.251.250.30" )
obj.SetChar( "Shift_JIS" )
 
hashResult = obj.GetAttribute()
puts hashResult['CityJName']
```

### 例外/メソッド成否を考慮した処理

```Ruby
require 'docodocoJP.rb'
 
begin
  obj = DocodocoJP.new( "APIキー1", "APIキー2" )
rescue Exception => e
  print "例外が発生しました\n"
  print e.message + "\n"
  exit
end
 
if(! obj.SetIP( "220.216.104.1" ) ) then
  puts "IPアドレスの形式が不正です"
  exit
end
 
if( obj.SetChar( "UTF-8" ) ) then
  puts "出力の文字コードがUTF-8に設定されました"
else
  puts "出力の文字コード変更に失敗しました"
end
 
hashObj = obj.GetAttribute()
 
hStatus = obj.GetStatus
print "ステータスメッセージは #{hStatus['message']} でした\n"
 
print "-----------\n"
hashObj.each{|key,value|
  print "#{key} : #{value} \n"
}
```

このスクリプトは成功時に以下のように出力します。

```Text
出力の文字コードがUTF-8に設定されました
ステータスメッセージは OK でした
-----------
IP : 220.216.104.1
DomainName : pref.shizuoka.jp
LineCode : t
LineJName : キャリア不明FTTH
・・・
（以下略）
```