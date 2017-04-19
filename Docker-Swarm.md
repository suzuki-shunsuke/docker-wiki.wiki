* https://docs.docker.com/engine/swarm/
* http://docs.docker.jp/compose/swarm.html
* http://docker-k8s-lab.readthedocs.io/en/latest/docker/docker-etcd.html
* https://coreos.com/etcd/
* http://knowledge.sakura.ad.jp/knowledge/4786/
* http://knowledge.sakura.ad.jp/knowledge/5197/

## 前提

* マルチホスト
* Docker Compose と組み合わせて使う
* KVSとしてetcdを使う
* Manager Node 3台、Worker Node 2台
* CentOS

## Nodeの作成

最初のMaster Node で

```
$ docker swarm init --advertise-addr <IP アドレス>
```

Nodeを追加する場合

```
$ docker swarm join-token [manager|worker]
```

を実行すると実行すべきコマンドが出力される。

## docker daemonの設定の変更


変更が終わったら再起動

```
$ systemctl restart docker
```

## serviceの作成

https://docs.docker.com/engine/reference/commandline/stack_deploy/

```
$ docker stack deploy -c docker-compose.yml <stack名>
```