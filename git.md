# Git
#### たまに使うから忘れるコマンド
- tag
```
git tag -a 1.0.3 -m 'v1.0.3'
git push origin 1.0.3
```

- rename
```
git mv -f Readme.md README.md
```


#### 空のディレクトリを管理する
 logやcacheのディレクトリは管理外にするパターンがあるが、デプロイした時にディレクトリを作成するスクリプトを組まないといけなくなる。
 そのために、空のディレクトリは管理下にする方法。

 - ディレクトリの作成。
 ```
$ mkdir log cache
 ```

 - 作成したディレクトリの中身に.gitkeepファイルを置く。
 ```
$ cd log
$ touch .gitkeep
 ```

### sourceからgitのインストール
- 各種パッケージをインストールする。
```
yum install curl-devel expat-devel gettext-devel openssl-devel zlib-devel perl-ExtUtils-MakeMaker
```

- gitのインストール
```
wget https://www.kernel.org/pub/software/scm/git/git-2.4.3.tar.gz
```

- 解凍
```
tar zxvf git-2.4.3.tar.gz
ls
cd git-2.4.3
```

- インストール先を設定するため、--prefixオプションを利用してプレフィックスを設定する
```
./configure --prefix=/usr/local
```

- ビルドを実行する。
```
make prefix=/usr/local all
```
- ビルドしたものをインストールする
```
make prefix=/usr/local install
```

- gitのURL変更
```
git remote set-url origin https://team-torino@bitbucket.org/torino-dev/choiplus_web.git
```
