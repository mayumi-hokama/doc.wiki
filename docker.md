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
- ↑で作ったVMの起動
```
docker-machine start コンテナ名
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
