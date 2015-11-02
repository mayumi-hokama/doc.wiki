# インストール

## 手順

- git clone してくる。
```
sudo git clone https://github.com/phalcon/cphalcon.git
```

- インストールする
```
cd cphalcon/build
sudo ./install
```

- php.iniに追加する
```
extension=phalcon.so
```

- サーバー再起動
```
sudo /etc/init.d/httpd restart
```

- 再起動したらブラウザでアクセス！

#### 以下エラー発生した場合

- logファイルエラー
```
fopen(/var/www/html/tp/app/log/glovertp.log): failed to open stream: Permission denied in 〜
```
ディレクトリ権限の変更を行う。
```
chmod -R 777 /var/www/html/tp/app/log
```

- voltエラー
```
Phalcon\Mvc\View\Engine\Volt\Exception: Volt directory can't be written
```

## phpstormのphalcon設定（ローカル）

- コード補完を使う  

 - 適当な場所でcloneする
```
git clone https://github.com/phalcon/phalcon-devtools.git
```

 - phpstormの設定を行う  
```
phpstorm -> preferences -> Languages, Frameworks -> php -> include_pathを追加
配置した場所/phalcon-devtools/ide/2.0.8 を指定
```

 - voltを認識させる
```
phpstorm -> preferences -> File Type -> Twing　を探して.voltを追加する
```
