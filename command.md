# command

## よく使うけど忘れるーやつ

#### SCP（ファイルアップ）
```
scp -P 49100 tp_first.sql root@refcru_server:~/

scp -P ポート ローカルファイル scp先
```

#### SCP（ファイルダウンロード）
```
scp -i .ssh/tukurel.pem -r ec2-user@52.192.162.140:/var/www/html ./html/
```
