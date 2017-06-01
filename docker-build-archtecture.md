より効率的に目的のDocker Imageを構築するためのアーキテクチャを考える

```
install.sh  # コンポーネントをインストールするスクリプト
Dockerfile
doucker_build/
  main.sh
  baseimage-docker/
    main.sh
```

```dockerfile
COPY doucker_build/ /doucker_build/
RUN bash /doucker_build/main.sh
```

```
# docker_build/main.sh
#!/bin/bash

set -e

cd `dirname $0`
bash baseimage-docker/main.sh

rm -Rf /docker_build
```

* Dockerfileでビルド
* RUNの中はシェルスクリプトで構成
  * 公式のDocker Imageはシェルスクリプトで作られていることが多く、そういった既存のリソースを有効活用できる
  * 再利用しやすい
  * 環境に依存しない
* Dockerfileからは/docker_build/main.shを呼び出すのみ
* コンポーネントごとにシェルスクリプトを分割
  * 再利用性を高める
* 各コンポーネントのシェルスクリプトはどこから実行されても正常に動作する前提
* 各コンポーネントのシェルスクリプトは/docker_build配下にある前提

## 各コンポーネントを独立して開発する

* 各コンポーネントをGitHubでホスティング
* インストールコマンドを用意する

### インストールコマンド

* リポジトリのルートディレクトリで実行
* 自身の依存コンポーネントをインストールし、依存コンポーネントのインストールスクリプトを再帰的に実行
  * 再帰的に依存コンポーネントをインストールできなければならない
* gitのsubモジュールは使いたくない
* 依存コンポーネントを重複してインストールしないようにする(同じ階層にインストールする)

```
$ bash install.sh
```

```
git clone https://github.com/suzuki-shunsuke/baseimage-docker docker_build/baseimage-docker
bash docker_build/baseimage-docker/install.sh
```