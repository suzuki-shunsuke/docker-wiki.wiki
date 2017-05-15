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
