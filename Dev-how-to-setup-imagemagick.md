# 初めに

Provisioningで入ったImageMagickは、コマンドラインからは/usr/bin/convertとして使えますがPHP中でImagick::として使えるようにはなっていません。

以下の手順で使えるようにします。

（注）　なぜか私のMacにはProvisioningでImageMagickがインストールされなかったので、ImageMagickのインストールからやり直しました。そのため、少しバージョンが古いです。Provisioningで入る新しいImageMagickでは動作しない可能性があります。いずれ森さんが検証＆更新してくださる予定です。

# 作業手順

1. `yum install -y ImageMagick`

1. `yum install -y ImageMagick-devel`

1. `yum install gcc-c++.x86_64`

1. `pecl install Imagick`

1. `Please provide the prefix of Imagemagick installation [autodetect] : `と出たらエンター

1. php.iniにエクステンションを記述 `extension=imagick.so`

1. apacheを再起動

1. imagick が適用されているかを確認 `php -m | grep imagick`

1. `imagick`と表示されればOK！