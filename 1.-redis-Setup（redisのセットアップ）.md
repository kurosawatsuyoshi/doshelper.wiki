## redisの導入について
redisのセットアップについて記載します  

### redis のインストール
redis のホームページからソースをダウンロードします  
落とすバージョンにあわせて適宜ファイル名を変更してください  
```
$ wget http://download.redis.io/releases/redis-2.8.2.tar.gz
$ tar xzf redis-2.8.*.tar.gz
$ cd redis-2.8.*
$ make
$ sudo make install
```
デフォルトは /usr/local/bin/ に導入されます  
インストール先を変更する場合は、~~redis-2.8.*/src 配下の Makefile を手動で変更します~~  
引数 PREFIX にパス名をつけて`make install`します
```
$ sudo make install PREFIX=インストール先ディレクトリ名
```

### redis ユーザとグループの作成
redis インスタンスを起動するユーザとグループを作成します  
ログインの必要性はないので、nologin を必ず指定します  
```
$ sudo groupadd redis
$ sudo useradd -s /sbin/nologin -M -g redis redis
```

### redis のワークディレクトリ作成
データファイルや起動プロセスIDを格納するディレクトリを作成します  
あわせて redis ユーザへの書き込み権限を付与します  
```
$ sudo mkdir /var/run/redis
$ sudo chmod 755 /var/run/redis
$ sudo chown redis:redis /var/run/redis
```
  
### redis のログ出力ディレクトリ作成
ログ出力先を作成して redis ユーザに書き込み権限を付与します  
```
$ sudo mkdir /var/log/redis
$ sudo chmod 755 /var/log/redis
$ sudo chown redis:redis /var/log/redis
```
  
### redis 設定ファイルの作成
設定ファイルの格納ディレクトリを作成し、既に用意されている設定ファイルをコピーします  
```
$ sudo mkdir /etc/redis
$ sudo chown redis.redis /etc/redis
$ sudo cp -p ./redis-2.8.*/redis.conf /etc/redis/redis.conf
```
デーモン起動とログの出力場所を設定します  
bind にIPアドレスをセットすると、接続できるサーバを制限できます  
セキュリティの確保のため、ローカル接続のみ（127.0.0.1）とし、接続時のパスワードも指定しておきましょう  
※ redis冗長化の構築時で、さらに iptables または bind により見直します  
```  
$ sudo vi /etc/redis/redis.conf
daemonize yes                         # デーモン起動にします
pidfile /var/run/redis/redis.pid      # redis プロセス番号を管理するファイル
port 6379                             # 起動ポート
bind 127.0.0.1                        # 接続サーバのIP制限（0.0.0.0=無制限）
loglevel notice                       # ログ出力レベル（debug/info/notice...）
logfile "/var/log/redis/redis.log"    # ログファイル
dbfilename "dump_redis.rdb"           # RDB（永続性担保のデータファイル）格納先
dir "/var/run/redis"                  # redis実行時のワークディレクトリ
requirepass hoge                      # パスワード（適当に変更してください）
maxclients 1024                       # 接続最大数（ulimit -n で確認してください）
```
  
### redis の起動確認
redis ユーザで、引数に設定ファイルを指定して起動させます  
```
$ sudo -u redis sh -c "/usr/local/bin/redis-server /etc/redis/redis.conf"
$ ps -e | grep redis
  3706 ?  00:00:00 redis-server　　★ 出力されることを確認します
```

ログファイルを参照し、正常に起動されているかを確認します  
```
$ tail -30 /var/log/redis/redis.log
                _._                                                  
           _.-``__ ''-._                                             
      _.-``    `.  `_.  ''-._           Redis 2.8.2 (00000000/0) 64 bit
  .-`` .-```.  ```\/    _.,_ ''-._                                   
 (    '      ,       .-`  | `,    )     Running in stand alone mode
 |`-._`-...-` __...-.``-._|'` _.-'|     Port: 6379
 |    `-._   `._    /     _.-'    |     PID: 3048
  `-._    `-._  `-./  _.-'    _.-'                                   
 |`-._`-._    `-.__.-'    _.-'_.-'|                                  
 |    `-._`-._        _.-'_.-'    |           http://redis.io        
  `-._    `-._`-.__.-'_.-'    _.-'                                   
 |`-._`-._    `-.__.-'    _.-'_.-'|                                  
 |    `-._`-._        _.-'_.-'    |                                  
  `-._    `-._`-.__.-'_.-'    _.-'                                   
      `-._    `-.__.-'    _.-'                                       
          `-._        _.-'                                           
              `-.__.-'                                               

[3048] 15 Nov 17:16:30.446 # Server started, Redis version 2.8.2
[3048] 15 Nov 17:16:30.446 * DB loaded from disk: 0.000 seconds
[3048] 15 Nov 17:16:30.446 * The server is now ready to accept connections on port 6379
$
```

redis クライアントで接続します  
```
$ /usr/local/bin/redis-cli -p 6379
```

パスワードを入力後、PING コマンドで PONG が返却されることを確認します  
```
127.0.0.1:6379> auth hoge
OK
127.0.0.1:6379> ping
PONG
```
  
redis サーバを終了させます  
PING コマンドで返却されないこと、ps コマンドで出力されないことを確認します  
```
127.0.0.1:6379> shutdown
not connected> ping
Could not connect to Redis at 127.0.0.1:6379: Connection refused
not connected> exit
$ ps -e | grep redis
```

### 自動起動スクリプト
redis はインストールしただけでは自動で起動されません  
用意された自動起動スクリプトをコピーして、サーバの再起動でも起動させるようにします  
```
$ sudo cp -p ./redis-2.8.*/utils/redis_init_script /etc/init.d/redis
$ sudo vi /etc/init.d/redis
```
  
設定方法はOS環境にあわせ適宜変更してください  
  
[CentOS5/6,Fedora]  
```
# chkconfig: 345 70 15
```
[Debian/Ubuntu]  
```
### BEGIN INIT INFO
# Provides: redis
# Required-Start: $syslog $remote_fs bootlogs
# Required-Stop: $syslog $remote_fs
# Should-Start: $local_fs
# Should-Stop: $local_fs
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
### END INIT INFO
```
  
自動起動スクリプトで起動できることを確認します  
```
$ sudo /etc/init.d/redis start
$ ps -e | grep redis
$ /usr/local/bin/redis-cli -p 6379
127.0.0.1:6379> auth hoge
OK
127.0.0.1:6379> ping
PONG
127.0.0.1:6379> exit
```

自動起動スクリプトで終了できることを確認します  
```
$ sudo /etc/init.d/redis stop
Stopping ...
Redis stopped
$ ps -e | grep redis
$ /usr/local/bin/redis-cli -p 6379
Could not connect to Redis at 127.0.0.1:6379: Connection refused
```

### redis の自動起動（サービス）登録  
各OSのサービス管理プログラムを利用します  
  
[CentOS 5/6, Fedora]  
```
$ sudo chkconfig redis on
$ chkconfig --list | grep redis
redis  0:off  1:off  2:on  3:on  4:on  5:on  6:off
```
[Debian, Ubuntu]  
```
$ sudo update-rc.d redis defaults 20
$ sudo sysv-rc-conf --list redis
redis  0:off  1:off  2:on  3:on  4:on  5:on  6:off
```
  
### メモリオーバーコミットの設定
redis の起動時は、ログに以下メッセージが表示されています  
```
# WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
    [15050] 16 Jan 22:17:28.303 * DB loaded from disk: 0.000 seconds
```
Linux では実メモリーとスワップ領域が足りなくなると、メモリ確保プロセスを強制終了させる仕様があります（OOMKiller）  
```
0：空き容量がなければ実行中のプロセスを強制終了する（デフォルト）
1：制限ギリギリまでメモリがあるように振る舞い、確保できなければ実行中のプロセスを強制終了する
2：空き容量がない場合はエラーを発生させる
```
  
redis はデータ永続化（AOF ログ保存）の際、格納データの2倍のメモリを要求しますが、もしメモリの確保（allocate）に失敗した場合はエラーが発生し、OOMKiller によりプロセスが強制終了される可能性があります  
したがって、メモリ確保エラーで apache プロセスが強制終了されないよう、メモリ枯渇時の振る舞いを設定します  

ワーニングには、vm.overcommit_memory = 1 をセットするように表示されていますが、doshelper は redis エラーが発生した場合、すべてのリクエストを受け渡す（スルーする）仕組みにしているため、エラーを誘発させる"2"でセットします  
システム設定ファイルの変更後は、サーバを再起動させてください  
```
$ sudo cp -p /etc/sysctl.conf /etc/sysctl.conf_`date '+%Y%m%d'`
$ sudo vi /etc/sysctl.conf
vm.overcommit_memory = 2

$ sudo shutdown -r now
```
  
  
## Appendix
### crackit/crack@redis.io
セキィリティ対策は重要です。  
redisコマンドの “config set dbfilename” 機能を悪用した、redis 起動ユーザ権限で任意のファイルが作成できる攻撃手法が公開されています。  
（＝ sshの公開鍵を配置してリモートログイン用の穴を開けてしまう）  
  
redis著者による攻撃考察は[こちら](http://antirez.com/news/96)  
  
攻撃を受けると、crackit というキーが登録され、sshキーとcrack@redis.io がバリューとして登録されます。 
他サーバとの接続検証などで、bind設定（IPアドレス制限）を解放した場合、その後閉じることを忘れずに実施してください。  
  
なお対処方は、  
① redis.conf の bind でIPを制限する（閉じる）  
ローカルIPアドレスのみ接続できるように指定し、redisを再起動する  
　`$ sudo vi /etc/redis/redis.conf`  
　`bind  127.0.0.1`  
　`$ sudo /etc/init.d/redis restart`  
  
② iptables でredisのポートを閉じる  
redisのポートにアクセスできるIPアドレスのみ指定し、iptabelsを再起動する  
`$ sudo vi /etc/sysconfig/iptables`  
 [IP帯域で許可する場合]  
　　`-A INPUT -p tcp -m tcp -s [接続させるIP帯域] –dport 6379 -j ACCEPT`  
 [ポート閉塞する場合]  
　　6397の行をコメントアウト（もしくは6379関連は記載しない）  
  
その後、redisを再起動します。  
`$ sudo /etc/init.d/iptables restart`  
  
### パッケージで導入する場合
redis をパッケージでインストールする方法です  
ただし redis は標準パッケージには格納されていないので、各種リポジトリ設定が必要となります  
また冗長化構成（redis-sentinel）を採用する場合は、redis 2.4.16 または 2.6.0-rc6 以降のバージョンが必要です    
あわせてパッケージ導入される各ファイルの配置先（ディレクトリ）がバラバラなので確認しておきましょう  
```
$ sudo updatedb
$ locate redis-server
$ locate redis-sentinel
$ locate redis.conf
$ locate redis-cli
```
（配置先の例）  
　redis本体　　　　：/usr/bin/redis-server  
　redis-sentinel ：/usr/bin/redis-sentinel  
　redis設定ファイル：/etc/redis/redis.conf  
　redisクライアント：/usr/bin/redis-cli  
  
[CentOS 5/6]  
CentOS 5/6 の標準リポジトリに redis は存在しません（2015/11/15時点）  
導入には remi リポジトリが必要です。[導入方法はこちら](https://github.com/kurosawatsuyoshi/doshelper/wiki/2.-Repository-Install%E3%80%80%EF%BC%88%E3%83%AA%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E3%81%AE%E5%B0%8E%E5%85%A5%EF%BC%89)  
  
なお remi 版の redis は gperftools の tcmalloc を利用しているため gperftools-libs もインストールします  
```
$ yum info --enablerepo=remi redis
Version : 2.8.9
$ sudo yum install gperftools --enablerepo=epel
$ sudo yum install --enablerepo=remi redis
```
  
[CentOS 7]  
rpm パッケージを利用します  
jemalloc を利用しているため同時にインストールします  
```
$ wget http://dl.fedoraproject.org/pub/epel/7/x86_64/j/jemalloc-3.6.0-1.el7.x86_64.rpm
$ sudo rpm -ivh jemalloc-3.6.0-1.el7.x86_64.rpm
$ wget http://dl.fedoraproject.org/pub/epel/7/x86_64/r/redis-2.8.19-1.el7.x86_64.rpm
$ sudo rpm -ivh redis-2.8.19-1.el7.x86_64.rpm
```
  
[Debian 5/6]  
Debian の標準リポジトリに redis は存在しません（2015/1/14時点）  
導入には dotdeb リポジトリが必要です。[導入方法はこちら](https://github.com/kurosawatsuyoshi/doshelper/wiki/2.-Repository-Install%E3%80%80%EF%BC%88%E3%83%AA%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E3%81%AE%E5%B0%8E%E5%85%A5%EF%BC%89)  
  
導入可能な redis バージョンを確認して、バージョンを指定してインストールします  
```
$ sudo apt-get update
$ apt-cache showpkg redis-server
Provides:
2:2.8.19-1~dotdeb.1 - 　　★ 2.8以上であることを確認してください
2:1.2.6-1 -

$ sudo apt-get install redis-server=2:2.8.19-1~dotdeb.1
続行しますか [Y/n]? y
Starting redis-server: redis-server.
```

パッケージ版では自動起動されます  
起動された redis の状態を確認します  
```
$ ps -ef | grep redis
redis 10995 1 0 21:57 ? 00:00:00 /usr/bin/redis-server 127.0.0.1:6379
```
redis に接続してバージョンを確認します
```
$ redis-cli info | grep redis_version
redis_version:2.8.19
```
  
なお redis の設定ファイルは、/etc/ 配下に redis.conf として作成されます  
ソース導入と同じように設定ファイルを編集して再起動してください  
