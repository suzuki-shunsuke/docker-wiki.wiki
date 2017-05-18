## 結論

上手く行かなかった。docker daemonが起動しない。

```
cat /var/log/docker.log 
time="2017-05-18T00:11:36.215020289Z" level=info msg="libcontainerd: new containerd process, pid: 10176" 
Error starting daemon: error initializing graphdriver: operation not permitted
```

## 手順

debian:9.0 に https://docs.docker.com/engine/installation/linux/debian/ に従ってDocker CEをインストールしてみた。

```
#!/bin/bash

set -e

erun() {
  echo "===================="
  echo "+ $@"
  echo "===================="
  "$@"
}

DEPS=(
  apt-transport-https
  ca-certificates
  curl
  gnupg2
  software-properties-common
)

erun apt-get update
# erun apt-get remove -y docker docker-engine
erun apt-get install -y ${DEPS[@]}
erun curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -
erun add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
erun apt-get update
erun apt-get install -y docker-ce
```

サービスを起動しようとするが、失敗

```
$ service docker start
[ ok ] Starting Docker: docker.
$ service docker status
[FAIL] Docker is not running ... failed!
```