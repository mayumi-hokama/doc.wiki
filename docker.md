# dockerについて
### インストール


### dockerコマンド

 - プロセス確認
```
docker ps
```
 - イメージ確認
```
docker images
```
 - commit
```
docker commit refcru_base refcru:2.6.7
```
 - 環境コピーして起動
```
ex)
docker run -d -p 49100:22 -p 49102:443 -p 49101:80 --name hokama refcru:base /etc/service.sh
```

### docker toolBox

- Linuxコンテナの作成
```
docker-machine create --driver virtualbox default
```

- VMの一覧
```
docker-machine ls
```

- VMの起動
```
docker-machine start コンテナ名
```

- VMの再起動
```
docker-machine restart コンテナ名
```

- VM起動時下記エラー出た場合の対応
```
Starting VM...
Started machines may have new IP addresses. You may need to re-run the `docker-machine env` command.
```

- 環境設定を行う
```
toma-no-MacBook-Air:~ hokamamayumi$ docker-machine env altruism
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.99.101:2376"
export DOCKER_CERT_PATH="/Users/hokamamayumi/.docker/machine/machines/altruism"
export DOCKER_MACHINE_NAME="altruism"
# Run this command to configure your shell:
# eval "$(docker-machine env altruism)"
toma-no-MacBook-Air:~ hokamamayumi$ eval "$(docker-machine env altruism)"
```

- VMの停止
```
docker-machine stop コンテナ名
```

- nginxの起動
```
docker run -d -P --name web nginx
```

- IPアドレスの確認
```
docker-machine ip コンテナ名
```


- centOSインストール
```
docker pull centos:centos6
```

- インストールしたcentOSを起動
```
docker run -i -t centos:centos6 /bin/bash
```

- ポートフォワードしながら起動
```
docker run -d -it -p 50080:80 -p 50443:443 -p 50022:22 --hostname tenpo --name tenpo centos:6.6/http /bin/bash
```

- 起動しているコンテナに接続
```
docker attach <コンテナID or NAME>
```

- exitして消してしまった場合
```
 docker start コンテナID
```

- 停止したコンテナの削除
```
docker rm コンテナID
```
- docker-machineコマンドhelp
```
docker-machine --help
```

- dockerコマンドhelp
```
docker --help
```

- docker-machine 起動時のエラー
```
Error checking TLS connection: Error checking and/or regenerating the certs: There was an error validating certificates for host "192.168.99.101:2376": x509: certificate is valid for 192.168.99.100, not 192.168.99.101
You can attempt to regenerate them using 'docker-machine regenerate-certs [name]'.
```

```
docker-machine regenerate-certs バーチャルボックス名
```

## docker hubについて
- docker hubへのpush
 - image作成
 ```
 docker commit minpakuhost maruo39/minpakuhost:1.0.0
 ```
 - login
 ```
 docker login
 ```
 - push
 ```
 docker push maruo39/minpakuhost:1.0.0
 ```
