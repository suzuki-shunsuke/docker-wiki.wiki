https://docs.docker.com/engine/tutorials/dockervolumes/

## Data volumes

* volumeはコンテナが生成された際に初期化される
* コンテナのベースイメージが指定されたマウントポイントにデータを保持している場合、ボリューム初期化時にデータがコピーされる  
* ただし、ホストのディレクトリをマウントした場合はコピーされない
* data volumesはコンテナ間で共有、再利用される
* コンテナを削除してもvolumeは削除されない
* data volumeは明示的に削除しない限り、削除されない

### Data volumeの追加

* -v オプション
* DockerfileのVOLUME instruction

```
$ docker run -d -P --name web -v /webapp training/webapp python app.py
```

### Mount a shared-storage volume as a data volume

次のコマンドはflockerというvolume driverを用いて my-named-volumeという名前付きのvolumeを生成する。
コンテナ内からはこのvolumeには /webapp としてアクセスできる。
このコマンドを実行する前に[flocker](https://flocker-docs.clusterhq.com/en/latest/docker-integration/manual-install.html)をインストールしよう。 flockerをインストールしたくないなら、local driverに置き換えよう。

```
$ docker run -d -P \
  --volume-driver=flocker \
  -v my-named-volume:/webapp \
  --name web training/webapp python app.py
```

コンテナ内で用いる前にvolumeを生成するために、docker volume createコマンドが使える。

```
# my-named-volumeという名前のvolumeを作成
$ docker volume create -d flocker --opt o=size=20GB my-named-volume
# my-named-volumeをマウントしてコンテナを生成
$ docker run -d -P \
  -v my-named-volume:/webapp \
  --name web training/webapp python app.py
```

## Creating and mounting a data volume container

If you have some persistent data that you want to share between containers, or want to use from non-persistent containers, it’s best to create a named Data Volume Container, and then to mount the data from it.

Let’s create a new named container with a volume to share. While this container doesn’t run an application, it reuses the training/postgres image so that all containers are using layers in common, saving disk space.

コンテナ間で共有したい永続的なデータがある場合、名前付きのData Volume Containerを作成し、そのコンテナからデータをマウントするのがベストである。

```
$ docker create -v /dbdata --name dbstore training/postgres /bin/true
$ docker run -d --volumes-from dbstore --name db1 training/postgres
```