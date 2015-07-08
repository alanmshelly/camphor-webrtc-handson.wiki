### リポジトリURL : https://github.com/alanmshelly/camphor-webrtc-handson

----

### ローカルサーバを立てる(ポート番号は自由)

#### OSX/Linux
python -m SimpleHTTPServer 8080

php -S localhost:8080
 * php 5.4以上、自分のIPアドレスを指定

#### Windows
python -m http.server 8080

https://cesanta.com/products.shtml
 * 一番右のMeerkat - lightweight をダウンロードし、ソースコードが入っているフォルダーに入れて実行

### SkyWayの開発者登録

新規の方はこちらから
https://skyway.io/ds/registration

登録済みの方はこちらから
https://skyway.io/ds/

### APIキーの払い出しとドメイン登録

SkyWayのダッシュボードから払い出して下さい
 * 利用可能ドメインに **localhost** を登録

### ソースコードをcloneまたはダウンロード

git clone https://github.com/alanmshelly/camphor-webrtc-handson.git
 * handsonブランチ：ハンズオン用のコード（こちらで作業して下さい）
 * gh-pagesブランチ：動くコード（参考までに）

### TURNサーバについて

ソースコードに記載のTURNサーバ接続用の情報は、ハンズオンのために用意したものです。  
日常使いは出来ません。  
予告なく停止します。  

### SkyWay開発ドキュメント（参考）

http://nttcom.github.io/skyway/docs/

### デモ（参考）

字幕付き電話
https://skyway.io/examples/caption-phone/

HTML5 JUMBOTRON
https://jt.skyway.io/

### サービス

WebRTC Chat on SkyWay
https://chat.skyway.io/