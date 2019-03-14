# 共通設計_モバイル対応

## 目次

- [前提]
- [配置場所]
- [必須初期設定の例]
- [補足]

### 前提

CakePHP3のデフォルト配置構成を踏襲する。

テンプレートファイルの切り替えはCakePHP3のデフォルトプラグインを使用する。

### 配置場所

#### モバイルのテンプレート

`ROOT/plugins/Mobile`を作成して配置する。

モバイルのテンプレートが存在しない場合はデフォルトのテンプレートを使用すること。

#### タブレットのテンプレート

`ROOT/plugins/Tablet`を作成して配置する。

タブレットのテンプレートが存在しない場合はデフォルトのテンプレートを使用すること。

#### 構成の例

```
ROOT
├ plugins
│ ├ Mobile
│ │ ├ src
│ │ │ └ Template
│ │ │    ├ Element
│ │ │    ├ Email
│ │ │    ├ Error
│ │ │    ├ Layout
│ │ │    └ Pages
│ │ └ webroot
│ │    ├ css
│ │    ├ font
│ │    ├ img
│ │    ├ js
│ │    └ scss
│ └ Tablet
│    ├ src
│    │ └ Template
│    │    ├ Element
│    │    ├ Email
│    │    ├ Error
│    │    ├ Layout
│    │    └ Pages
│    └ webroot
│       ├ css
│       ├ font
│       ├ img
│       ├ js
│       └ scss
├ src
│ ├ Template
│ │ ├ Element
│ │ ├ Email
│ │ ├ Error
│ │ ├ Layout
│ │ └ Pages
└ webroot
   ├ css
   ├ font
   ├ img
   ├ js
   └ scss
```

### 必須初期設定の例

`ROOT/config/bootstrap.php`に以下を追加する。

```
Plugin::load('Mobile');
Plugin::load('Tablet');
```

`ROOT/src/Controller/AppController.php`に以下を追加する。

```
public function beforeRender(Event $event)
{
    省略
    // Mobileの中にTabletが含まれるため先に判定
    if ($this->request->isTablet()) {
        $this->viewBuilder()->theme('Tablet');
    } elseif ($this->request->isMobile()) {
        $this->viewBuilder()->theme('Mobile');
    }
}
```

### 補足

- [テンプレートの切り替え(概要)](http://tamago-engineer.hateblo.jp/entry/2016/07/15/002530)
- [テンプレートの切り替え(詳細)](http://qiita.com/maimai-swap/items/6a88c3d0549b0a519de1)
- [モバイルの判定](http://easyramble.com/mobile-access-detection-with-cakephp.html)
