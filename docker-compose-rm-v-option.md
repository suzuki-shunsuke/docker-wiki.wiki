## docker-compose rm の -v オプション

https://docs.docker.com/compose/reference/rm/

docker-compose rm はデフォルトではコンテナにアタッチされているボリュームを削除しない。

それが原因でmysqlコンテナ作り直した際にAccess Deniedと言って怒られてることがある。

```
$ docker-compose rm -v
```

Dockerのボリュームに関しては

* https://github.com/chadoe/docker-cleanup-volumes
* https://docs.docker.com/engine/reference/commandline/volume_ls/

```
$ docker help volume
```