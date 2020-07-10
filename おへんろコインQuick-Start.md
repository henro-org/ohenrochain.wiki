## おへんろコインのブロックチェーンを始まるガイドブック
このページはおへんろコインのブロックチェーンを簡単に始まる手順を説明しています。  
ここではCenOS7環境を元に説明します。

### ダウンロード
以下のgitコマンドでおへんろコインのブロックチェーンをダウンロードします。  
```
[min@ohenro ~]$ git clone https://github.com/henro-org/ohenrochain.git  
Cloning into 'ohenrochain'...  
remote: Enumerating objects: 60, done.  
remote: Counting objects: 100% (60/60), done.  
remote: Compressing objects: 100% (53/53), done.  
remote: Total 60 (delta 20), reused 38 (delta 6), pack-reused 0  
Unpacking objects: 100% (60/60), done.
```
ダウンロードしたohenrochainディレクトリに移動します。  
```
[min@ohenro ~]$ cd ohenrochain
[min@ohenro ohenrochain]$
```
### インストール  
以下のnpmコマンドを利用しておへんろコインのブロックチェーンをインストールします。  
```
[min@ohenro ohenrochain]$ npm install
```
```
npm WARN blockchain-server@1.0.0 No repository field.
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.4 (node_modules/fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.4: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})

added 635 packages from 376 contributors and audited 17772 packages in 7.153s
found 809 vulnerabilities (479 low, 12 moderate, 317 high, 1 critical)
  run `npm audit fix` to fix them, or `npm audit` for details
```
上記のようにwarningメッセージが出るので以下のaudit fixコマンドを実行し、直します。  
```
[min@ohenro ohenrochain]$ npm audit fix --force
```
メッセージの最後に以下のようなメッセージが出るとOKです。
```
fixed 211 of 211 vulnerabilities in 17918 scanned packages
  1 package update for 62 vulnerabilities involved breaking changes
  (installed due to `--force` option)
```
### 実行  
**基本実行**  
以下のコマンドで単体ノードを実行します。  
```
[min@ohenro ohenrochain]$ npm run dev
```
以下のようなメッセージが表示されたらOKです。
```
> blockchain-server@1.0.0 dev /home/min/ohenrochain
> nodemon ./app

[nodemon] 2.0.2
[nodemon] to restart at any time, enter `rs`
[nodemon] watching dir(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting `node ./app`
Listening for peer-to-peer connections on: 5001
Listening on port 3001
```
**ポートを指定して実行**  
ポートを指定して実行する場合は以下のように実行します。  
```
[min@ohenro ohenrochain]$ HTTP_PORT=3002 P2P_PORT=5002 npm run dev
```
以下のように「Listening on port 3002」メッセージが出て、指定したポートで実行されたことが分かります。  
```
> blockchain-server@1.0.0 dev /home/min/ohenrochain
> nodemon ./app

[nodemon] 2.0.2
[nodemon] to restart at any time, enter `rs`
[nodemon] watching dir(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting `node ./app`
Listening for peer-to-peer connections on: 5002
Listening on port 3002
```
### ブラウザから確認  
ブラウザからhttp://ohenro.org/devchain001/blocksへ接続します。
以下のようなテキストがブラウザに表示されると成功です。
```
[{"timestamp":"Genesis Time","lastHash":"------","hash":"f1r57-h45h","data":[],"nonce":0,"difficulty":4}]
```
指定したポートによってアクセスするURLは以下になります。
|  ポート  |  URL  |
| ---- | ---- |
|  3001  |  http://ohenro.org/devchain001/blocks  |
|  3002  |  http://ohenro.org/devchain002/blocks  |
|  3003  |  http://ohenro.org/devchain003/blocks  |
|  3004  |  http://ohenro.org/devchain004/blocks  |
|  3005  |  http://ohenro.org/devchain005/blocks  |