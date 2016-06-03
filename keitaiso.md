# 形態素解析取り組み
## ソースファイルの説明
- script
  - analysis.sh - 対象ディレクトリのテキストを読み込み、形態素解析処理をしてくれるanalysis.pyを呼び出して処理させる。

  - convert.sh - pdf2txtを使って対象のPDFをテキストに変換し出力する。
- view
  - index.php - index.phpからよびだされるview。


- analysis.py - 形態素解析を行い、分かち書きしたデータをmongoDBへ格納する。script/anakysis.shから呼び出される。（安さんscriptを多少改変）

- cluster.py - k-meansを使ってクラスタリングを行う。

- index.php - webページから指定した単語で対象のレジュメを検索する。Elasticsearch使用。

- vector.py - word2vecを使ってベクトル化を行う。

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

## word2vec
- wikiペディアのデータをダウンロードし、wp2txtで不要なXML削除(1日ぐらいかかる)
 - 参考記事：http://qiita.com/wwacky/items/8a9eb543171afea90c0a

- word2vecインストールしmakeまでの道のり
 - 参考記事①：http://saiyu.cocolog-nifty.com/zug/2014/02/word2vec-1867.html
 - 参考記事②：http://chalow.net/2014-05-21-1.html

- python word2vecインストール
 - 参考記事：http://createfield.com/word2vec%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95

 - 下記エラーになったら、

   ```
   Command "python setup.py egg_info" failed with error code 1 in /tmp/pip-build-KSh7Wx/word2vec/
   ```

  - 以下を実行

   ```
   sudo pip install Cython
   ```

- Python + word2vec
 - 参考記事：http://yuku-tech.hatenablog.com/entry/20110623/1308810518   

- gensimをインストール
 - 参考記事：http://yuku-tech.hatenablog.com/entry/20110623/1308810518

- `ImportError: No module named bz2`
```
sudo cp /usr/lib64/python2.6/lib-dynload/bz2.so /opt/python/lib/python2.7/
```

- word2vecにて100次元の平均値を格納する
 - Elasticsearch用に新たなindexを作成する

 ```
 curl -XPUT 'http://localhost:9200/_river/resume0422indexvector/_meta' -d '{
     "type": "mongodb",
     "mongodb": {
       "db": "resume0422",
       "collection": "vector"
     },
     "index": {
       "name": "resume0422indexvector",
       "type": "vector"
     }
 }'
 ```

## k-meansにてクラスタリングをする
- Pythonのライブラリscikit-learnをインストールする
```
sudo pip install scikit-learn
```
 - 使ってみる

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
- pythonのunicodeについて
 - 参考記事：http://d.hatena.ne.jp/kaito834/20090921/1253539430

 - 自然言語処理について
  - 参考記事：http://d.hatena.ne.jp/hiroppon/20130903/1378180060

- pymongoについて
 - 参考記事：http://yut.hatenablog.com/entry/20110819/1313711055
