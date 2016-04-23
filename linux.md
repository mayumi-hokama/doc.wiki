# Linux関連

#### php55をインストールする

- epelのリポジトリ
```
sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
```

- remiのリポジトリ
```
sudo rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
```

#### SSHの設定

- sshdのインストール
```
# yum install openssh
# yum install openssh-server
#
# cp /etc/ssh/sshd_config /etc/ssh/sshd_config.orig
#
# sed -ri 's/UsePAM yes/#UsePAM yes/g' /etc/ssh/sshd_config
# sed -ri 's/#UsePAM no/UsePAM no/g' /etc/ssh/sshd_config
#
# /etc/init.d/sshd start
```
- monitのインストール
```
# yum install monit
#
# service monit --version
service ver. 0.91
#
# vi /etc/monit.d/sshd
check process sshd
    with pidfile "/var/run/sshd.pid"
    start program "/etc/init.d/sshd start"
    stop program "/etc/init.d/sshd stop"
    if failed port 22 protocol ssh then restart
    if 5 restart within 5 cycles then alert
#
# /etc/init.d/monit restart
Shutting down monit:
Starting monit:
```
- scpコマンドインストール
```
yum install openssh-clients
```

### SSLの設定

- 秘密鍵の作成
```
[root@tenpo conf.d]# openssl genrsa -aes128 -out server.key 2048
Generating RSA private key, 2048 bit long modulus
............+++
......................+++
e is 65537 (0x10001)
Enter pass phrase for server.key:
Verifying - Enter pass phrase for server.key:
```
- CSR（証明書の基になる情報）の作成　(server.csr)  

```
openssl req -new -key server.key -sha256 -out server.csr
Enter pass phrase for server.key:パスフレーズ
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.

Country Name (2 letter code) [AU]:JP
State or Province Name (full name) [Some-State]:Osaka
Locality Name (eg, city) []:Osaka-shi,Chuo-ku
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Example Inc.
Organizational Unit Name (eg, section) []:Example Section
Common Name (eg, YOUR name) []:example.com
Email Address []:空白

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:空白
An optional company name []:空白
```
- 公開鍵の作成
```
[root@tenpo conf.d]# openssl x509 -req -days 365 -sha256 -in server.csr -signkey server.key -out server.crt
Signature ok
subject=/C=JP/ST=Tokyo/L=Suginamiku/O=Hokama Inc./OU=Example Section/CN=altruism
Getting Private key
Enter pass phrase for server.key:
```

- SSLのインストール
```
[root@www ~]# yum install mod_ssl
[root@www ~]# vi /etc/httpd/conf.d/ssl.conf
# 77行目：行頭の＃を削除
DocumentRoot "/var/www/html"
# 78行目：＃を削除しサーバー名指定
ServerName www.server.world:443
# 105行目：証明書指定
SSLCertificateFile /etc/pki/tls/certs/server.crt
# 112行目：鍵ファイル指定
SSLCertificateKeyFile /etc/pki/tls/certs/server.key
[root@www ~]# /etc/rc.d/init.d/httpd restart
Stopping httpd:     [ OK ]
Starting httpd:     [ OK ]
```

- nginxのインストール
リポジトリファイル作作成
```
touch /etc/yum.repos.d/nginx.repo
vi /etc/yum.repos.d/nginx.repo
```
内容
```
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
```
インストール
```
yum install nginx
```

設定ファイル書き換え
```
 cd /etc/nginx/conf.d/*.conf
 vi xxxx.conf
```

設定ファイルチェック
```
 /etc/init.d/nginx configtest
```

設定反映
```
/etc/init.d/nginx reload
```
