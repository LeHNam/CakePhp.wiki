# Cheat sheet_CakePHP3

## Contents

- [プロジェクトの初期構成]
- [srcの初期構成]
- [プロジェクトの初期設定]
- [データベースの初期設定]
- [コントローラーの最小構造]
- [テンプレートの最小構造]
- [フォームヘルパーの確認]
- [モデルとデータベース]
- [コンポーネントの使用可否]
- [キャッシュのクリア]

### プロジェクトの初期構成

```
ROOT      - プロジェクトTOP
├bin     - 実行ファイルが格納される場所
├config  - 設定ファイルが格納される場所
├logs    - ログファイルが格納される場所
├plugins - プラグインが格納される場所
├src     - 通常プログラムが格納される場所
├tests   - 試験プログラムが格納される場所
├tmp     - 一時ファイルが格納される場所
├vendor  - 外部プログラムが格納される場所
└webroot - アプリケーションTOP
```

### srcの初期構成

```
src          - 通常プログラムTOP
├Console    - コンソールプログラム
├Controller - コントローラー
├Model      - モデル
├Shell      - シェルプログラム
├Template   - テンプレート
└View       - ビュー
```

### プロジェクトの初期設定

```
config/app.php - プロジェクト全体の設定
```

#### app.phpの初期構成

```
return [
    'debug'          => 値,
    'App'            => 配列,
    'Security'       => 配列,
    'Asset'          => 配列,
    'Cache'          => 配列,
    'Error'          => 配列,
    'EmailTransport' => 配列,
    'Email'          => 配列,
    'Datasources'    => 配列,
    'Log'            => 配列,
    'Session'        => 配列,
];
```

### データベースの初期設定

```
'Datasources' => [
    'default' => 配列, - 通常プログラムで使用される設定
    'test' => 配列,    - 試験プログラムで使用される設定
],
```

#### defaultの初期構成

```
'default' => [
    'className'        => クラス名,
    'driver'           => ドライバ名,
    'persistent'       => 持続的接続設定,
    'host'             => ホスト名,
    'port'             => ポート,
    'username'         => ユーザー名,
    'password'         => パスワード,
    'database'         => データベース名,
    'encoding'         => エンコーディング,
    'timezone'         => タイムゾーン,
    'flags'            => PDOインスタンスに引き継ぐ定数の連想配列,
    'cacheMetadata'    => メタデータのキャッシュ設定,
    'log'              => クエリログ設定,
    'quoteIdentifiers' => SQL生成時に引用符で囲む設定,
    'init'             => 接続生成時にDBに送信されるクエリ,
    'url'              => DSN文字列,
],
```

### コントローラーの最小構造

`/src/Controller/SampleController.php`を作成し以下のロジックを記述する。

これはテンプレートが存在しなくても動作する。

```
<?php
namespace App\Controller;

use App\Controller\AppController;

class SampleController extends AppController
{
    public function index() {
        $this->autoRender = false;
        echo "Sample";
    }
}
```

### テンプレートの最小構造

`/src/Template/Sample/index.ctp`を作成し以下のロジックを記述する。

```
<div>
    <h3>Index Page</h3>
    <p><?= $message ?></p>
    <form method="post" action="/sample/index">
        <input type="text" name="change-message" />
        <button type="submit">Submit</button>
    </form>
</div>
```

`/src/Controller/SampleController.php`を作成し以下のロジックを記述する。

```
<?php
namespace App\Controller;

use App\Controller\AppController;

class SampleController extends AppController
{
    public function index() {
        $changeMessage = $this->request->data('change-message');
        if (isset($changeMessage)) {
            $this->set('message', $changeMessage);
        } else {
            $this->set('message', 'Sample');
        }
    }
}
```

### フォームヘルパーの確認

`/src/Template/Sample/index.ctp`を作成し以下のロジックを記述する。

フォームに入力した値がフォーム送信後も入力フォームに残っていることを確認する。

```
<div>
    <h3>Index Page</h3>
    <p><?= $message ?></p>
    <?= $this->Form->create(
        null,
        [
            'type' => 'post',
            'url'  => [
                'controller' => 'Sample',
                'action'     => 'index'
            ]
        ]
    ); ?>
    <?= $this->Form->text('change-message'); ?>
    <?= $this->Form->submit('Submit'); ?>
    <?= $this->Form->end(); ?>
</div>
```

### モデルとデータベース

CakePHP2 -> CakePHP3で大きく変わった部分である。

モデルはエンティティとテーブルという2つのクラスによって構成されるようになった。

#### エンティティクラス

データベースのデータをPHPのオブジェクトとして扱えるようにしたもの。

テーブルのデータをPHPのクラスに抽象化したもの。

#### テーブルクラス

データベースのテーブルへのアクセスに必要な情報を提供するもの。

テーブルとの間でやり取りするための仕組みを提供するもの。

#### テーブルを作成

CakePHP3でデータベースを利用する場合に最初にやるべきことはテーブルを作成することである。

```
create table persons (
    id int(11) auto_increment,
    name text not null,
    age int(3),
    mail text,
    primary key (id)
);
```

テーブル名はpersonsのように複数形になっているのが基本である。

#### モデルを作成

VagrantにSSHでログインする。

以下のコマンドを実行する。

ROOT: /vagrant/apps/alis2

```
$ cd ROOT/bin
$ ./cake bake model persons
```

コマンドが正常終了したことを確認する。

以下のファイルが生成されていることを確認する。

- ROOT/src/Model/Entity/Person.php
- ROOT/src/Model/Table/PersonsTable.php
- ROOT/tests/Fixture/PersonsFixture.php
- ROOT/tests/TestCase/Model/Table/PersonsTableTest.php

エンティティ名はPersonのように単数形になっているのが基本である。

#### エンティティクラスの最小構造

```
<?php
namespace App\Model\Entity;

use Cake\ORM\Entity;

class Person extends Entity
{

}
```

#### テーブルクラスの最小構造

```
<?php
namespace App\Model\Table;

use Cake\ORM\Table;
use Cake\ORM\Query;
use Cake\ORM\RulesChecker;
use Cake\Validation\Validator;

class PersonsTable extends Table
{
    public function initialize(array $config) {
        parent::initialize($config);

        $this->table('persons');
        $this->primaryKey('id');

        $this->entityClass('App\Model\Entity\Person');
    }

    public function validationDefault(Validator $validator) {
        return $validator;
    }
}
```

### コンポーネントの使用可否

場所によって使用可否が異なるので混乱回避のために統一した方がよい。

統一するならインスタンス化しか選択できない。

|使用方法|場所: Controller|場所: Component|場所: Shell|
|:-:|:-:|:-:|:-:|
|loadComponent|使用: 可|使用: 否|使用: 否|
|フィールド宣言|使用: 可|使用: 可|使用: 否|
|インスタンス化|使用: 可|使用: 可|使用: 可|

#### loadComponentの例

$this->Auth = $this->loadComponent('Auth');

#### フィールド宣言の例

public $components = ["Auth"];

#### インスタンス化の例

$this->Auth = new AuthComponent(new ComponentRegistry());

### キャッシュのクリア

VagrantにSSHでログインする。

以下のコマンドを実行する。

ROOT: /vagrant/apps/alis2

```
$ php ROOT/bin/cake cache clear_all
```
