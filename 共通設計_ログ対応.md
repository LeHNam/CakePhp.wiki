# 共通設計_ログ対応

## 目次

- [前提]
- [出力場所]
- [保存期間]
- [出力内容]
- [統一ルール]
- [必須初期設定の例]
- [補足]

### 前提

アプリケーションでのファイルへのログ出力はCakePHP3の機能を使用する。

アプリケーションでのデータベースへのログ出力は実施しない。

### 出力場所

#### 構成の例

```
ROOT
└ logs
   ├ admin ・・・ ACCAの管理画面の専用ログ(ToDo)
   ├ domain ・・・ DDDのESの専用ログ(ToDo)
   ├ client
   │ ├ edwin
   │ │  ├ モールA
   │ │  ├ モールB
   │ │  └ etc ・・・ モールが確定できない場合の専用ログ
   │ ├ クライアントA
   │ ├ クライアントB
   │ └ etc ・・・ クライアントが確定できない場合の専用ログ
   │     ├ モールA
   │     ├ モールB
   │     └ etc ・・・ クライアントとモールの両方が確定できない場合の専用ログ
   └ etc ・・・ どのパターンにも確定できない場合の専用ログ(ToDo)
```

#### 画面

LOGS: ROOT/logs/client/クライアント毎 直下

または

LOGS: ROOT/logs/client/etc 直下

|レベル|場所|開発|ステージング|本番|用途|処理継続|
|:-:|--|:-:|:-:|:-:|:-:|:-:|
|debug|LOGS/app-debug-YYYYMMDD.log|出力|出力|-|デバッグ|可|
|info|LOGS/app-info-YYYYMMDD.log|出力|出力|出力|通常の情報|可|
|notice|LOGS/app-notice-YYYYMMDD.log|出力|出力|出力|注意が必要な情報|可|
|warning|LOGS/app-warning-YYYYMMDD.log|出力|出力|出力|通常の警告|可|
|alert|LOGS/app-alert-YYYYMMDD.log|出力|出力|出力|即対処が必要な警告|可|
|error|LOGS/app-error-YYYYMMDD.log|出力|出力|出力|通常のエラー|可|
|critical|LOGS/app-critical-YYYYMMDD.log|出力|出力|出力|致命的なエラー|否|
|emergency|LOGS/app-emergency-YYYYMMDD.log|出力|出力|出力|CakePHPが動作不可能|否|

#### バッチ

LOGS: ROOT/logs/client/クライアント毎/モール毎 直下

または

LOGS: ROOT/logs/client/クライアント毎/etc 直下

または

LOGS: ROOT/logs/client/etc/モール毎 直下

または

LOGS: ROOT/logs/client/etc/etc 直下

|カテゴリ|レベル|場所|開発|ステージング|本番|用途|処理継続|
|:-:|:-:|--|:-:|:-:|:-:|:-:|:-:|
|商品情報|debug|LOGS/cli-item-debug-YYYYMMDD.log|出力|出力|-|デバッグ|可|
|商品情報|info|LOGS/cli-item-info-YYYYMMDD.log|出力|出力|出力|通常の情報|可|
|商品情報|notice|LOGS/cli-item-notice-YYYYMMDD.log|出力|出力|出力|注意が必要な情報|可|
|商品情報|warning|LOGS/cli-item-warning-YYYYMMDD.log|出力|出力|出力|通常の警告|可|
|商品情報|alert|LOGS/cli-item-alert-YYYYMMDD.log|出力|出力|出力|即対処が必要な警告|可|
|商品情報|error|LOGS/cli-item-error-YYYYMMDD.log|出力|出力|出力|通常のエラー|可|
|商品情報|critical|LOGS/cli-item-critical-YYYYMMDD.log|出力|出力|出力|致命的なエラー|否|
|商品情報|emergency|LOGS/cli-item-emergency-YYYYMMDD.log|出力|出力|出力|CakePHPが動作不可能|否|

#### API

LOGS: ROOT/logs/client/クライアント毎/モール毎 直下

または

LOGS: ROOT/logs/client/クライアント毎/etc 直下

または

LOGS: ROOT/logs/client/etc/モール毎 直下

または

LOGS: ROOT/logs/client/etc/etc 直下

|カテゴリ|レベル|場所|開発|ステージング|本番|用途|処理継続|
|:-:|:-:|--|:-:|:-:|:-:|:-:|:-:|
|在庫引当|debug|LOGS/api-stock-debug-YYYYMMDD.log|出力|出力|-|デバッグ|可|
|在庫引当|info|LOGS/api-stock-info-YYYYMMDD.log|出力|出力|出力|通常の情報|可|
|在庫引当|notice|LOGS/api-stock-notice-YYYYMMDD.log|出力|出力|出力|注意が必要な情報|可|
|在庫引当|warning|LOGS/api-stock-warning-YYYYMMDD.log|出力|出力|出力|通常の警告|可|
|在庫引当|alert|LOGS/api-stock-alert-YYYYMMDD.log|出力|出力|出力|即対処が必要な警告|可|
|在庫引当|error|LOGS/api-stock-error-YYYYMMDD.log|出力|出力|出力|通常のエラー|可|
|在庫引当|critical|LOGS/api-stock-critical-YYYYMMDD.log|出力|出力|出力|致命的なエラー|否|
|在庫引当|emergency|LOGS/api-stock-emergency-YYYYMMDD.log|出力|出力|出力|CakePHPが動作不可能|否|

### 保存期間

#### 画面

日単位/約6ヶ月(180日間)分保存/保存期間を過ぎたログは削除

#### バッチ

日単位/約6ヶ月(180日間)分保存/保存期間を過ぎたログは削除

### 出力内容

出力メッセージ以外のフォーマットはCakePHP3のデフォルトを使用する。

出力メッセージのフォーマットは各機能の開発時に設計を実施すること。

### 統一ルール

```
use Cake\Controller\Component;
use Cake\Controller\ComponentRegistry;
use App\Controller\Component\LogComponent;

$this->Log = new LogComponent(new ComponentRegistry());
```

|レベル|使用する関数|
|:-:|--|
|debug|$this->Log->debug(KEY_LOG_\*, CATEGORY_\*, CLIENT_\*, MALL_\*, "出力メッセージ");|
|info|$this->Log->info(KEY_LOG_\*, CATEGORY_\*, CLIENT_\*, MALL_\*, "出力メッセージ");|
|notice|$this->Log->notice(KEY_LOG_\*, CATEGORY_\*, CLIENT_\*, MALL_\*, "出力メッセージ");|
|warning|$this->Log->warning(KEY_LOG_\*, CATEGORY_\*, CLIENT_\*, MALL_\*, "出力メッセージ");|
|alert|$this->Log->alert(KEY_LOG_\*, CATEGORY_\*, CLIENT_\*, MALL_\*, "出力メッセージ");|
|error|$this->Log->error(KEY_LOG_\*, CATEGORY_\*, CLIENT_\*, MALL_\*, "出力メッセージ");|
|critical|$this->Log->critical(KEY_LOG_\*, CATEGORY_\*, CLIENT_\*, MALL_\*, "出力メッセージ");|
|emergency|$this->Log->emergency(KEY_LOG_\*, CATEGORY_\*, CLIENT_\*, MALL_\*, "出力メッセージ");|

`CATEGORY_*, CLIENT_*, MALL_*`を指定できない場合は`null`を指定すること。

上記以外は使用しないこと。

#### KEY_LOG_* の省略表記

CakePHP3の表記に準拠する。

```
/vendor/cakephp/cakephp/src/Log/Log.php

* ### Levels:
*
* - `LOG_EMERG` => 'emergency',
* - `LOG_ALERT` => 'alert',
* - `LOG_CRIT` => 'critical',
* - `LOG_ERR` => 'error',
* - `LOG_WARNING` => 'warning',
* - `LOG_NOTICE` => 'notice',
* - `LOG_INFO` => 'info',
* - `LOG_DEBUG` => 'debug',
```

### 必須初期設定の例

#### パーミッションの変更

##### ディレクトリ

|パス|パーミッション|
|--|:-:|
|ROOT/logs 配下全て|0777|
|ROOT/tmp 配下全て|0777|

##### ファイル

|パス|パーミッション|
|--|:-:|
|ROOT/logs 配下全て|0777|
|ROOT/tmp 配下全て|0777|

#### SECURITY_SALTの変更

`ROOT/config/app.php`を以下に変更する。

```
'Security' => [
    'salt' => env('SECURITY_SALT', '変更値'),
],
```

一度設定した`SECURITY_SALT`は二度と変更できないので注意すること。

#### タイムゾーンの変更

`ROOT/config/bootstrap.php`を以下に変更する。

```
date_default_timezone_set('Asia/Tokyo');
```

### 補足

- [CakePHP3.X ロギング](http://book.cakephp.org/3.0/ja/core-libraries/logging.html)
- [CakePHP3.X デバッグ](http://book.cakephp.org/3.0/ja/development/debugging.html)
- [CakePHP3.X 日単位でのログローテーション](http://tokumei-log.hatenablog.com/entry/2015/12/18/110044)
- [Security.salt 生成ツール](http://henkan.jp/cakephp/salt/)
