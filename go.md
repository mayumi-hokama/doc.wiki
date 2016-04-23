# Go

## goのインストール
### wgetで取得
```
cd /usr/local/src
wget https://storage.googleapis.com/golang/go1.5.2.linux-amd64.tar.gz
```

### 解凍する
```
tar -C /usr/local -xzf go1.5.2.linux-amd64.tar.gz
```

### パスを通す
```
export PATH=$PATH:/usr/local/go/bin
```

### テストコード描いてみる
```hello.go
package main

import "fmt"

func main() {
    fmt.Printf("hello, world\n")
}
```

### 実行してみる
```
go run hello.go
```
