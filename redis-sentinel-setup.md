## redis 冗長化構成の設定
redis を複数インスタンス起動させ、レプリケーション（データ同期）します  
redis の死活を redis-sentinel で監視し、異常検知で自動フェールオーバさせます  
なお redis-sentinel は、redis 2.4.16 または 2.6.0-rc6 以降のバージョンから利用できます  
[公式ドキュメント](http://redis.io/topics/sentinel) も参考にしてください  

### redis-sentinel のインストール
ソースから redis を導入した場合は、自動で redis-sentinel は導入されないので redis-2.8.*/src 配下のバイナリファイルをコピーします  
以下は /usr/local/bin/ に導入した場合です  
```
$ sudo cp -p ./src/redis-sentinel /usr/local/bin/
```

### redis 冗長化環境の構築
redis を3インスタンス、死活監視の redis-sentinel を3インスタンスで起動させる例です  
redis-sentinel の2インスタンスが、redis が停止と検知したら、slave インスタンスに master を切り替えます  
なお混乱を避けるため、最初にインストールした redis は利用しません（停止させ）  
ポートを変更して、新たに 3インスタンス を立ち上げます  
  
|名称|ポート|
|redis_1|6381|
|redis_2|6382|
|redis_3|6383|
|sentinel_1|206381|
|sentinel_2|206382|
|sentinel_3|206383|

### redis の複数インスタンス構築
redis を複数インスタンス起動するシェルを用意します  
すでに導入した起動シェルをコピーして編集します  
```
$ sudo cp -p /etc/init.d/redis /etc/init.d/redis_1
$ sudo vi /etc/init.d/redis_1
```
起動ポートとプロセスID管理ファイル、設定ファイルを変更します  
```
REDISPORT=6381
PIDFILE=/var/run/redis/redis_1.pid
CONF="/etc/redis/redis_1.conf"
```
Debian/Ubuntu系では、Provides の名称変更が必要です  
```
# Provides: redis_1
```



    [CentOS7以降の場合]
    起動スクリプトの方式が変更となっているので、下記手順で実施します
    sudo cp -p /usr/lib/systemd/system/redis.service /usr/lib/systemd/system/redis_1.service
    sudo vi /usr/lib/systemd/system/redis_1.service

    ExecStart=/usr/bin/redis-server /etc/redis/redis_1.conf --daemonize no

    自動起動登録と確認
    sudo systemctl enable redis_1.service
    sudo systemctl status redis_1.service

    設定ファイルの配置
    Redis の設定ファイルを用意します
    パッケージ導入された場合はデフォルトの設定ファイルを、ソースインストールの場合はソース展開先から設定ファイルをコピーします
    CentOS6以前
    [パッケージ導入の場合]
    sudo cp -p /etc/redis/redis.conf /etc/redis/redis_1.conf

    [ソースインストールの場合]
    sudo mkdir /etc/redis
    sudo cp -p /home/coco/Downloads/redis-2.8.*/redis.conf /etc/redis/redis_1.conf

    設定ファイルの権限とオーナーを変更します
    sudo chmod 644 /etc/redis/redis_1.conf
    sudo chown redis:redis /etc/redis/redis_1.conf

    CentOS7以降
    sudo mkdir /etc/redis
    sudo cp -p /etc/redis.conf /etc/redis/redis_1.conf

    以下の内容で設定ファイルを変更します
    接続させるウェブサーバを限定させることが必要です
    ただし bind は接続サーバの IPまたはhostname を全て登録しておく必要があるため、急な増減では接続できなくなります
    よって、Redis側では解放しておき、iptables で接続するサーバの帯域を設定しておきます
    なお環境構築時は接続確認できてから iptables を有効にするのが無難です

    sudo vi /etc/redis/redis_1.conf
    -------------------------------
    daemonize yes
    pidfile /var/run/redis/redis_1.pid
    port 6381
    bind 0.0.0.0
    logfile "/var/log/redis/redis_1.log"
    dbfilename dump_redis_1.rdb
    dir /var/run/redis/
    maxclients 512
    -------------------------------

    bind の設定はローカルIPもしくは全サーバの2パターンしか無いらしい。（2IPでは起動しない）
    bind 127.0.0.1
    or
    bind 0.0.0.0


構築時は 0.0.0.0 （またはコメントアウト） とし、接続制限を無効としておきます  

    iptablesの変更
    redisポートに対し、接続できるIPアドレス帯域を指定する
    sudo vi /etc/sysconfig/iptables
    -A INPUT -p tcp -m tcp -s 128.0.0.0/24 --dport 6379 -j ACCEPT



    設定ファイルで指定した各種ディレクトリが存在しなければ作成します
    [ログ出力ディレクトリ]
    ls -l /var/log/redis/
    [実行プロセス判断／永続化ダンプファイル格納ディレクトリ]
    ls -l /var/run/redis

    存在しない場合
    sudo mkdir /var/log/redis
    sudo chmod 755 /var/log/redis
    sudo chown redis:redis /var/log/redis
    sudo mkdir /var/run/redis
    sudo chmod 755 /var/run/redis
    sudo chown redis:redis /var/run/redis

    実行権限を付与し起動できることを確認します
    CentOS6以前
    sudo chmod 755 /etc/init.d/redis_1
    sudo /etc/init.d/redis_1 start

    CentOS7以降
    sudo systemctl start redis_1.service
    sudo systemctl stop redis_1.service
    sudo systemctl restart redis_1.service

    以下メッセージが表示される場合はクリーンしてください
    Warning: Unit file of redis_1.service changed on disk, 'systemctl daemon-reload' recommended.
    sudo systemctl daemon-reload

    起動した Redis のプロセスが表示されていること
    ps -ef | grep redis
    root       2282      1  0 21:22 ?        00:00:05 /usr/local/bin/redis-server *:6381             

    各種設定した内容で動作できているか？を確認します
    ログファイルが作成されているか？
    ls -l /var/log/redis/
    -rw-r--r-- 1 root root 15287  4月  4 23:35 2015 redis_1.log

    プロセスファイル／ダンプファイルが作成されているか？
    ls -l /var/run/redis/
    -rw-r--r-- 1 root root 493  4月  4 23:35 2015 dump_redis_1.rdb

    起動しないケース
    接続数には上限があるため bind で指定する IP の範囲はできるだけ絞り込むようにしてください
    ローカル接続の IP と、Jamhelper を導入するウェブサーバの IP 、Redis を複数分散させる場合はその IP を指定します
    # Creating Server TCP listening socket 172.16.0.0:6381: bind: Cannot assign requested address

    Redis起動時のvm.overcommit_memory警告対応
    Redis 起動時、ログファイルに以下メッセージが表示されている場合は対処が必要です
    tail -f /var/log/redis/redis_1.log

    # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
    [15050] 16 Jan 22:17:28.303 * DB loaded from disk: 0.000 seconds
    Linux のメモリ管理サブシステムに「メモリ・オーバーコミット」という実装されているメモリ以上の領域確保を実現できる機構があります。
    しかし実際にメモリ確保できていない領域にアクセスすればプロセス自体を終了させてしまうので Redis の動作環境としては好ましくないため無効化しておく必要があります。
    参考：http://dsas.blog.klab.org/archives/50706324.html

    システム設定ファイルに以下を記載し、再起動します
    sudo cp -p  /etc/sysctl.conf /etc/sysctl.conf_`date '+%Y%m%d'`

    sudo vi /etc/sysctl.conf
    -----------------------
    vm.overcommit_memory = 1
    -----------------------

    sudo shutdown -r now

    overcommit の設定詳細
    　0：デフォルト。メモリ要求あったとき空き容量がなければ実行中のプロセスを強制終了する
    　1：メモリを使い切るまでは十分なメモリがあるように振る舞う。それ以外は 0 と同じ。
    　2：メモリ要求があったときに空き容量がない場合はエラーを発生させる

、冗長制御を実現する Redis-Sentinel の設定を行います  

    Redisの冗長化構成
    Redisは2台以上の構成とします（以下例では、1台はMaster、2台はSlaveとしています。Master が異常の場合はSentinelで自動に切り替えします）

    既にMasterは redis_1 で構築済みなので Slave 用の2台を構築します
    Master で作成した設定ファイルをコピーして Slave 用の設定ファイルを作成します
    CentOS6以前
    sudo cp -p /etc/redis/redis_1.conf /etc/redis/redis_2.conf
    sudo cp -p /etc/redis/redis_1.conf /etc/redis/redis_3.conf
    sudo vi /etc/redis/redis_2.conf
    sudo vi /etc/redis/redis_3.conf
    -----------------------------------
    %s/redis_1/redis_2/g
    port 6382
    -----------------------------------
    %s/redis_1/redis_3/g
    port 6383
    -----------------------------------

    CentOS7以降
    sudo cp -p /usr/lib/systemd/system/redis_1.service /usr/lib/systemd/system/redis_2.service
    sudo cp -p /usr/lib/systemd/system/redis_1.service /usr/lib/systemd/system/redis_3.service
    sudo vi /usr/lib/systemd/system/redis_2.service
    sudo vi /usr/lib/systemd/system/redis_3.service
    -----------------------------------
    %s/redis_1/redis_2/g
    -----------------------------------
    %s/redis_1/redis_3/g
    -----------------------------------

    起動を確認します
    CentOS6以前、その他OS
    sudo /etc/init.d/redis_1 start
    sudo /etc/init.d/redis_2 start
    sudo /etc/init.d/redis_3 start

    CentOS7以降
    sudo systemctl start redis_2.service
    sudo systemctl start redis_3.service
    sudo systemctl stop redis_2.service
    sudo systemctl stop redis_3.service
    sudo systemctl restart redis_2.service
    sudo systemctl restart redis_3.service

    自動起動登録と確認
    sudo systemctl enable redis_2.service
    sudo systemctl enable redis_3.service
    sudo systemctl status redis_2.service
    sudo systemctl status redis_3.service

    以下メッセージが表示される場合はクリーンしてください
    Warning: Unit file of redis_1.service changed on disk, 'systemctl daemon-reload' recommended.
    sudo systemctl daemon-reload

    ls -l /var/run/redis/
    -rw-r--r-- 1 root root 493  4月  5 00:30 2015 dump_redis_1.rdb
    -rw-r--r-- 1 root root  18  4月  5 00:30 2015 dump_redis_2.rdb
    -rw-r--r-- 1 root root  18  4月  5 00:30 2015 dump_redis_3.rdb
    -rw-r--r-- 1 root root   5  4月  5 00:30 2015 redis_1.pid
    -rw-r--r-- 1 root root   5  4月  5 00:34 2015 redis_2.pid
    -rw-r--r-- 1 root root   5  4月  5 00:34 2015 redis_3.pid

    ps -ef | grep redis
    root       9323      1  0 00:30 ?        00:00:00 /usr/local/bin/redis-server *:6381                
    root       9366      1  0 00:34 ?        00:00:00 /usr/local/bin/redis-server *:6382                
    root       9374      1  0 00:34 ?        00:00:00 /usr/local/bin/redis-server *:6383

    接続を確認します
    なおこの時点では全て Master 起動となります
    redis-cli -p 6381 info | egrep 'role|port'
    tcp_port:6381
    role:master

    redis-cli -p 6382 info | egrep 'role|port'
    tcp_port:6382
    role:master

    redis-cli -p 6383 info | egrep 'role|port'
    tcp_port:6383
    role:master

    Redis-Sentinelの冗長化環境の構築
    複数の Redis サーバを 1台はMaster、残りを Slave とし、Sentinel で監視させ多数決判定による自動切換（冗長化）構成をつくります

    設定ファイルのコピー
    [ソースインストールの場合]
    ls -l ~/Downloads/redis-2.8.2/sentinel.conf
    sudo cp -p ~/Downloads/redis-2.8.2/sentinel.conf /etc/redis/sentinel_1.conf

    [パッケージインストールに場合]
    ls -l /etc/redis/sentinel.conf
    sudo cp -p /etc/redis/sentinel.conf /etc/redis/sentinel_1.conf

    [RPMインストールの場合]
    sudo cp -p /etc/redis-sentinel.conf /etc/redis/sentinel_1.conf

    設定ファイルの作成
    起動するポートの変更と、瞬断時に5秒で切り替えを判断するように設定します（確認は30秒まで）
    なおSentinel は稼働時に conf ファイルへ直接プロセスから書き込みをおこなうので権限も変更しておきます
    sudo vi /etc/redis/sentinel_1.conf
    -----------------------------------
    daemonize yes
    port 26381
    dir "/tmp"
    sentinel monitor mymaster 127.0.0.1 6381 3
    sentinel down-after-milliseconds mymaster 5000
    sentinel failover-timeout mymaster 30000
    sentinel config-epoch mymaster 7
    -----------------------------------

    sudo cp -p /etc/redis/sentinel_1.conf /etc/redis/sentinel_2.conf
    sudo vi /etc/redis/sentinel_2.conf
    -----------------------------------
    port 26382
    -----------------------------------

    sudo cp -p /etc/redis/sentinel_1.conf /etc/redis/sentinel_3.conf
    sudo vi /etc/redis/sentinel_3.conf
    -----------------------------------
    port 26383
    -----------------------------------

    sudo chmod 644 /etc/redis/sentinel_1.conf
    sudo chmod 644 /etc/redis/sentinel_2.conf
    sudo chmod 644 /etc/redis/sentinel_3.conf

    sudo chown redis:redis /etc/redis/sentinel_1.conf
    sudo chown redis:redis /etc/redis/sentinel_2.conf
    sudo chown redis:redis /etc/redis/sentinel_3.conf

    Redis-Sentinel の自動起動ファイルの作成
    CentOS7以降
    sudo cp -p /usr/lib/systemd/system/redis-sentinel.service /usr/lib/systemd/system/redis-sentinel-1.service
    sudo vi /usr/lib/systemd/system/redis-sentinel-1.service

    ExecStart=/usr/bin/redis-sentinel /etc/redis/sentinel_1.conf --daemonize no
    ExecStop=/usr/bin/redis-shutdown sentinel_1

    起動確認をします
    sudo systemctl start redis-sentinel-1.service

    CentOS6以前
    sudo cp -p /etc/init.d/redis-server-1 /etc/init.d/redis-sentinel-1
    sudo vi /etc/init.d/redis-sentinel-1

    [Debian]
    -----------------------------------
    ### BEGIN INIT INFO
    # Provides: redis-sentinel-1
    # Required-Start: $syslog $remote_fs bootlogs
    # Required-Stop: $syslog $remote_fs
    # Should-Start: $local_fs
    # Should-Stop: $local_fs
    # Default-Start: 2 3 4 5
    # Default-Stop: 0 1 6
    # Description: Redis Sentinel is a KVS server.
    # Short-Description: redis-sentinel-1
    ### END INIT INFO

    DAEMON=/usr/local/bin/redis-sentinel
    DAEMON_ARGS=/etc/redis/sentinel-1.conf
    NAME=redis-sentinel-1
    DESC=redis-sentinel-1
    PIDFILE=$RUNDIR/redis-sentinel-1.pid
    -----------------------------------

    [CentOS5/6]
    -----------------------------------
    # chkconfig: 345 85 15
    # description: Redis Sentinel
    # processname: redis-sentinel-1
    # pidfile: /var/run/redis/redis-sentinel-1.pid
    # config: /etc/redis/sentinel-1.conf
    name="redis-sentinel-1"
    pidfile="/var/run/redis/sentinel-1.pid"
    REDIS_CONFIG="/etc/sentinel-1.conf"
    [ -e /etc/sysconfig/redis-sentinel ] && . /etc/sysconfig/redis-sentinel
    -----------------------------------

    起動確認をします
    sudo /etc/init.d/redis-sentinel-1 start

    Slave 分の起動ファイルを作成します
    CentOS7以降
    sudo cp -p /usr/lib/systemd/system/redis-sentinel-1.service /usr/lib/systemd/system/redis-sentinel-2.service
    sudo cp -p /usr/lib/systemd/system/redis-sentinel-1.service /usr/lib/systemd/system/redis-sentinel-3.service
    sudo vi /usr/lib/systemd/system/redis-sentinel-2.service
    -----------------------------------
    :%s/sentinel_1/sentinel_2/g
    -----------------------------------
    sudo vi /usr/lib/systemd/system/redis-sentinel-3.service
    -----------------------------------
    :%s/sentinel_1/sentinel_3/g
    -----------------------------------

    CentOS6以前
    sudo cp -p /etc/init.d/redis-sentinel-1 /etc/init.d/redis-sentinel-2
    sudo cp -p /etc/init.d/redis-sentinel-1 /etc/init.d/redis-sentinel-3

    sudo vi /etc/init.d/redis-sentinel-2
    -----------------------------------
    :%s/sentinel-1/sentinel-2/g
    -----------------------------------

    sudo vi /etc/init.d/redis-sentinel-3
    -----------------------------------
    :%s/sentinel-1/sentinel-3/g
    -----------------------------------

    起動確認をします
    CentOS7以降
    sudo systemctl start redis-sentinel-2.service
    sudo systemctl start redis-sentinel-3.service

    CentOS6以前
    sudo /etc/init.d/redis-sentinel-2 start
    sudo /etc/init.d/redis-sentinel-3 start

    ps -ef | grep redis
    redis    25783     1  0 11:44 ?        00:00:01 /usr/local/bin/redis-server 127.0.0.1:6381               
    redis    25793     1  0 11:44 ?        00:00:01 /usr/local/bin/redis-server 127.0.0.1:6382               
    redis    25803     1  0 11:44 ?        00:00:01 /usr/local/bin/redis-server 127.0.0.1:6383               
    redis    26896     1  0 13:19 ?        00:00:00 /usr/local/bin/redis-sentinel *:26381                  
    redis    26917     1  0 13:21 ?        00:00:00 /usr/local/bin/redis-sentinel *:26382                  
    redis    26927     1  0 13:21 ?        00:00:00 /usr/local/bin/redis-sentinel *:26383                  

    2台を Slave に切り替えます
    redis-cli -p 6382 slaveof 127.0.0.1 6381
    redis-cli -p 6383 slaveof 127.0.0.1 6381

    redis-cli -p 6381 info | grep role
    redis-cli -p 6382 info | grep role
    redis-cli -p 6383 info | grep role
    ★ 6381  が role:master、残りが role:slave となっていることを確認します

    Master に値をセットし、Slave に反映されることを確認します
    redis-cli -p 6381 set test 1
    redis-cli -p 6381 get test
    redis-cli -p 6382 get test
    redis-cli -p 6383 get test

    redis-cli -p 6381 del test
    redis-cli -p 6381 get test
    redis-cli -p 6382 get test
    redis-cli -p 6382 get test

    Master 終了時に自動で切り替わることを確認します
    redis-cli -p 6381 info | grep role
    redis-cli -p 6382 info | grep role
    redis-cli -p 6383 info | grep role

    redis-cli -p 6381 shutdown

    redis-cli -p 6381 info | grep role　　エラー
    redis-cli -p 6382 info | grep role　　 Master に昇格していること
    redis-cli -p 6383 info | grep role　　Slave のままであること

    sudo /etc/init.d/redis-server-1 start　1号機を起動して5秒以上経過してから

    redis-cli -p 6381 info | grep role　　Slave で起動していること
    redis-cli -p 6382 info | grep role　　 Master のままであること
    redis-cli -p 6383 info | grep role　　Slave のままであること

    自動起動の設定
    サーバ起動時にサービスを自動で起動、停止を管理するツールを確認します
    Redhat/CentOS系では chkconfig 、Debian系では sysv-rc-conf を利用します

    CentOS7以降
    sudo systemctl enable redis-sentinel-1.service
    sudo systemctl enable redis-sentinel-2.service
    sudo systemctl enable redis-sentinel-3.service

    CentOS6以前
    sudo chkconfig --add redis-server-1
    sudo chkconfig --add redis-server-2
    sudo chkconfig --add redis-server-3
    sudo chkconfig --add redis-sentinel-1
    sudo chkconfig --add redis-sentinel-2
    sudo chkconfig --add redis-sentinel-3
    chkconfig --list | grep redis

    sudo chkconfig redis-server-1 on
    sudo chkconfig redis-server-2 on
    sudo chkconfig redis-server-3 on
    sudo chkconfig redis-sentinel-1 on
    sudo chkconfig redis-sentinel-2 on
    sudo chkconfig redis-sentinel-3 on
    chkconfig --list | grep redis

    [Debian]
    sudo sysv-rc-conf redis-server-1 on
    sudo sysv-rc-conf redis-server-2 on
    sudo sysv-rc-conf redis-server-3 on
    sudo sysv-rc-conf redis-sentinel-1 on
    sudo sysv-rc-conf redis-sentinel-2 on
    sudo sysv-rc-conf redis-sentinel-3 on
    sysv-rc-conf --list | grep redis

    動作確認
    sudo shutdown -r now

    自動起動しないケース
    bind にIP帯域で指定した場合、起動できなかった
    自動起動時のログはデフォルトでは画面でしか表示されないため、ログ出力するようにし確認する
    sudo vi /etc/default/bootlogd
    BOOTLOGD_ENABLE=Yes

    自動起動のログ出力先
    [Debian]
    /var/log/boot

    [Ubuntu]
    /var/log/boot.log


別のサーバから接続できないことを確認しましょう  
```
$ redis-cli -h 180.131.137.177 -p 6379
    Could not connect to Redis at 180.131.137.177:6379: Connection refused
    not connected> exit

ダンプの採取方法を変更する
　高負荷が懸念されるサイト、ウェブサーバと同居させる環境などでは、
　定期的なファイルへのデータダンプをさせない手法も検討できます
    AOF は使用しない。




