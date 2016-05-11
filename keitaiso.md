# 形態素解析取り組み

## サーバー準備
- mecabインストール
 - 参考記事： http://qiita.com/ShingoOikawa/items/175be8a472ec8ed8a707
 - 参考記事： http://qiita.com/saicologic/items/ab70e14f7e2ec2ee0b4d


- word, excelがPythonでlinux上だと簡単に変換できないので、libreofficeを使う
 - 参考記事：http://qiita.com/y_irabu/items/5d916562744b05c5fc82
 - 変換コマンド

   ```
   soffice --headless --convert-to pdf:writer_pdf_Export --outdir ../pdf *.doc
   ```


- Pythonでpdfを解析できるようにする
 - 参考記事：http://qiita.com/nezuq/items/75e8366d68c66e56ff53


- Python2.7じゃないと使えないモジュールがあったので入れた
 - 参考記事：http://www.infology.jp/noknowit/view/platform/2015/11/linux_centos6_7_install_and_uninstall_python_2_7_9_from_source.xhtml

- 安さんスクリプで実行

## 日本語全文検索のためにやったこと
- mongoDB + elasticsearch のインストール
 - 参考記事：http://qiita.com/ichiwa/items/aee0116f8f93c520fbcf

```
Elasticsearchのindex作る
例）
curl -XPUT 'http://localhost:9200/_river/resume0422/_meta' -d '{
    "type": "mongodb",
    "mongodb": {
      "db": "resume0422",
      "collection": "resume"
    },
    "index": {
      "name": "resume0422index",
      "type": "resume"
    }
}'

```
## pythonからmongoDBを接続できるように
- pipのインストール（なければ）
 - get-pip.pyのダウンロード

   ```
   wget https://bootstrap.pypa.io/get-pip.py
   ```

 - コマンド実行
  ```
   sudo python get-pip.py
  ```

- pymongoのインストール

  ```
  sudo pip install pymongo
  ```

  - コードからmongoDB呼び出して書き込む
   - ハマったポイント
     - mecabでsurfaceが文字化けする箇所がある
      - 参考記事：http://shogo82148.github.io/blog/2012/12/15/mecab-python/
      - ガベージコレクション、スコープ問題

### word2vec
- wikiペディアのデータをダウンロードし、wp2txtで不要なXML削除(1日ぐらいかかる)
 - 参考記事：http://qiita.com/wwacky/items/8a9eb543171afea90c0a

- word2vecインストールしmakeまでの道のり
 - 参考記事：http://chalow.net/2014-05-21-1.html


### Tips
- mongoDBコマンド
 - 参考記事：http://qiita.com/svjunic/items/285e9cf20169d70aa1fa

- libreoffice
 - コマンド

```
 libreoffice --headless --nologo --nofirststartwizard --outdir ./ --convert-to pdf ファイル名

 libreoffice --headless --nologo --nofirststartwizard --outdir ../pdf/ --convert-to pdf pgr.doc


 soffice --headless --convert-to pdf:writer_pdf_Export *.doc
```
