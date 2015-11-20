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
 
