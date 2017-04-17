https://docs.docker.com/engine/reference/commandline/service_create/#add-bind-mounts-or-volumes

2種類のmountsをサポートしており、それによって他のコンテナやホストOS上のファイルやディレクトリを読み書きしたりできる。

* data volumes (しばしば単にvolumesと呼ばれる)
* bind-mounts

更に、Dockerは tmpfs mountsをサポートしている。
bind-mountではマウントされているホスト上のファイルやディレクトリにコンテナからアクセスできるようになる。
bind-mountは読み込み専用か、読み書き可能のどちらか。

> bind-mountsはホストとコンテナの結びつきが強すぎる気がする

named volumeはコンテナから必要とされる永続データを、コンテナを生成するのに必要なイメージやホストマシンから分離するための仕組みである。
named volumeはDockerによって生成・管理され、たとえそのvolumeを使っているコンテナがなくなっても消えたりはしない。
named volume中のデータはコンテナやホストマシンから共有できる。
Dockerはvolumesを生成、管理、マウントするためにvolume driverを使う。
Docker commands を使って volumesをバックアップしたりリストアできる。

