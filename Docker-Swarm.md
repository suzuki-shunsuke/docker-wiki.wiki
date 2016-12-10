```
# 最初のManagerでswarmの初期化
$ docker swarm init --advertise-addr IPアドレス
# Tokenには Manager 用と Worker用がある
# ManagerはstaticなIPを持っているべき
# Managerは3個ぐらい
# PORTは2377
$ docker swarm join --token TOKEN HOST:PORT
# nodeの一覧
$ docker node ls
# serviceの作成
# このserviceの定義をdocker composeを使って出来たら良かったんだけど、出来ない？
# TODO: ボリュームについて調べる
$ docker service create \
    -e 環境変数 \
    --mode ["replicated" | "global"] \  # デフォルトは"replicated" scaleで数を指定するか、各nodeに一個ずつ生成するか
    --name サービス名  \
    -p ポート  \
    イメージ  \
    COMMAND
# サービスの一覧
$ docker service ls
# サービスの詳細
$ docker service inspect サービス名
# サービスの削除
$ docker service rm サービス名
# サービスのscale
$ docker service scale サービス名=スケール数
# サービスの更新
# TODO: ダウンタイムなしでデプロイする方法を確認
$ docker service update
```