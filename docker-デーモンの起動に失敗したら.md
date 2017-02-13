Dockerデーモンを動かしているサーバを再起動してDockerデーモンを起動しようとするとエラーが発生することがある。

```
$ sudo service docker start
Job for docker.service failed because the control process exited with error code.
See "systemctl status docker.service" and "journalctl -xe" for details.
```

```
$ journalctl -xe | less
```

```
[graphdriver] prior storage driver \"aufs\" failed: driver not supported
```

```
Error starting daemon: error initializing graphdriver: driver not supported
```

## 対応

http://stackoverflow.com/questions/33357824/prior-storage-driver-aufs-failed-driver-not-supported-error-starting-daemon

```
$ sudo apt-get install linux-image-extra-`uname -r` && sudo modprobe aufs
```