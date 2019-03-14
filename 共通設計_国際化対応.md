# 共通設計_国際化対応

## 目次

- [前提]
- [統一ルール]
- [必須初期設定の例]
- [使用方法]
- [階層構成]
- [補足]

### 前提

対応する言語は日本語と英語とする。

CakePHP3の国際化と地域化の機能を使用する。

### 統一ルール

|charset属性|エンコード方式|文字コード|
|:-:|:-:|:-:|
|UTF-8|UTF-8|UTF-8|

|言語|言語コード_国コード|翻訳ディレクトリ|初期対応|
|:-:|:-:|:-:|:-:|
|日本語|ja_JP|ja_JP|○|
|英語(アメリカ)|en_US|en_US|○|
|英語(イギリス)|en_GB|en_GB|×|
|英語(カナダ)|en_CA|en_CA|×|
|英語(オーストラリア)|en_AU|en_AU|×|

### 必須初期設定の例

#### 翻訳ファイルの雛型作成の例

VagrantにSSHでログインする。

以下のコマンドを順番に実行する。

ROOT: /vagrant/apps/alis2

```
$ cd /home/vagrant
$ ROOT/bin/cake i18n
> E
[ROOT/src/] > Enterを押下
[D] > D
[n] > y
[ROOT/src/Locale] > Enterを押下
[n] > y
> Q
```

`ROOT/src/Locale`配下に生成された`default.pot`を`default.po`に名称変更する。

#### 言語ごとの翻訳ファイルの配置

|言語|場所|備考|初期配置|
|:-:|--|--|:-:|
|日本語|/src/Locale/ja_JP/default.po|名称変更不可/配置必須|○|
|英語 (アメリカ)|/src/Locale/en_US/default.po|名称変更不可/配置必須|○|
|英語 (イギリス)|/src/Locale/en_GB/default.po|名称変更不可/配置必須|×|
|英語 (カナダ)|/src/Locale/en_CA/default.po|名称変更不可/配置必須|×|
|英語 (オーストラリア)|/src/Locale/en_AU/default.po|名称変更不可/配置必須|×|

原則`default.po`以外の`*.po`ファイルはコントローラー単位で作成する。

例)

`TopController.php` -> `TopController.po`

`AdminTopController.php` -> `AdminTopController.po`

名称変更不可/配置必須の`default.po`は共通の翻訳ファイルとして使用する。

#### 言語の切り替えの例

`/src/Controller/AppController.php`に以下を追加する。

```
use Cake\I18n\I18n;

public function beforeFilter(Event $event)
{
    $language = $this->userInfo->getUserLevel(KEY_LANGUAGE);
    $country = UserInfo::getUserLevel(KEY_COUNTRY);

    // ToDo Const
    if ($language === 'ja' && $country === 'JP') {
        I18n::locale('ja_JP');
    } elseif ($language === 'en') {
        if ($country === 'US') {
            I18n::locale('en_US');
        } else {
            I18n::locale('en_US');
        }
    } else {
        I18n::locale('ja_JP');
    }

    // Usage: Template
    // $this->viewVars['language'];
    // $this->viewVars['country'];
    $this->set('language', $language);
    $this->set('country', $country);
}
```

### 使用方法

`*.po`ファイルの末尾に以下の組み合わせで記述する。

```
msgid "ID"
msgstr "文字列"
```

テンプレートファイルに以下の形式で記述する。

`<?= __d(翻訳ファイル名称, msgid); ?>`

例)

`<?= __d('TopController', 'title'); ?>`

### 階層構成

翻訳ファイル(*.po)の配置場所と実際の使用例は下記のようになる。

例: 商品一覧内部API関連

- クラス
  - /src/Controller/Client/InternalApi/AlisInternalApiController.php
  - /src/Controller/Client/InternalApi/ItemsListController.php

- 翻訳ファイル
  - /src/Locale/en_US/Controller/Client/InternalApi/AlisInternalApiController.po
  - /src/Locale/en_US/Controller/Client/InternalApi/ItemsListController.po
  - /src/Locale/ja_JP/Controller/Client/InternalApi/AlisInternalApiController.po
  - /src/Locale/ja_JP/Controller/Client/InternalApi/ItemsListController.po

```
・AlisInternalApiController.php
'message' => __d('/Controller/Client/InternalApi/AlisInternalApiController', 'notLogin'),

・ItemsListController.php
$message = __d('/Controller/Client/InternalApi/ItemsListController', 'inputParameterInvalid');
```

### 補足

- [CakePHP3.X 国際化と地域化](http://book.cakephp.org/3.0/ja/core-libraries/internationalization-and-localization.html)
- [CakePHP3.X I18Nシェル](http://book.cakephp.org/3.0/ja/console-and-shells/i18n-shell.html)
- [CakePHP3.X CakePHPの規約](https://book.cakephp.org/3.0/ja/intro/conventions.html)
- [*.poファイルを更新しても反映されない場合](http://qiita.com/kiseragi/items/bed1b900e0371c57c962#poファイルを更新しても反映されない場合)
