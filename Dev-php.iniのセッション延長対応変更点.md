# 初めに

2017/09/07 時点のVMではphp.iniのセッションタイムアウトが24分(1440秒)となっています。

こちらを利便性を高める為に1日に延長します。

CakePHP側でも設定を行っていますが、念の為にphp.ini側も同様の設定とする為に下記の変更を行ってください。

# 作業手順

/etc/php.ini に対して下記の確認/変更を行ってください。

```
・1293行目付近
session.cookie_lifetime = 0

値が0であることを確認

・1321行目付近
session.gc_probability = 1

値が1であることを確認

・1335行目付近
変更前: session.gc_divisor = 1000
変更後: session.gc_divisor = 1

・1340行目付近
変更前: session.gc_maxlifetime = 1440
変更後: session.gc_maxlifetime = 86400
```

php.iniを変更したら、`sudo systemctl restart httpd` としてApacheを再起動する。

以上で手順は完了となります。
