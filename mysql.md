# MYSQL

### 設定
- rootパスワードの設定
```
# mysql -u root

mysql> update mysql.user set password=password('root用の任意パスワード') where user = 'root';
mysql> flush privileges; ← 変更を反映
mysql> exit;
```
