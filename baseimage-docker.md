https://github.com/phusion/baseimage-docker/blob/master/image/Dockerfile

## buildconfig

環境変数の設定

* ssh
* syslog
* cron

を無効化するかの設定

環境変数の設定なら毎回sourceする必要はない気がする

## prepare

* initramfs updates が grub や lilo を起動しようとするのを防止
* /etc/apt/sources.list の更新
* apt packageの不具合を修正
* initscripts updates が /dev/shm を壊すのを防ぐ
* apt-utilsのインストール
* aptのためにhttps support のインストール
* add-apt-repositoryのインストール
* 全パッケージのアップグレード
* localeの修正

## system_services

* init processのインストール
* runitのインストール
* syslog daemonとlogrotateのインストール(syslogを有効にしていたら)
* ssh serverのインストール(有効にしていたら)
* cron daemonのインストール(有効にしていたら)

## utilities

* よく使われるツールのインストール
  * curl
  * less
  * vim-tiny
  * psmisc
  * setuser

## fix_pam_bug

* Fixes https://github.com/docker/docker/issues/6345
* The Github is closed, but some apps such as pbuilder still triggers it.

## cleanup

* apt-get clean
* rm
  * /tmp/*
  * /var/tmp/*
  * /var/lib/apt/lists/*
  * /etc/ssh/ssh_host_*

## 環境変数

### DEBIAN_FRONTEND

teletype

http://qiita.com/udzura/items/576c2c782adb241070bc

> インストーラで使うユーザインタフェースを制御するものらしい。
> DEBIAN_FRONTEND=noninteractive のときは、インタラクティブな設定をしなくなる（＝入力待ちでブロックしなくなる）ので、自動インストールの際には便利だとか。

---

## サービスの追加

```
/etc/service/<NAME>/run
```

単純にコマンドを書くとrootユーザーで実行される。
`/sbin/setuser <ユーザー名> command` とすると指定したユーザーで実行される。