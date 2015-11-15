各OSで redis をパッケージインストールするには、各種リポジトリの導入が必要となります  
以下に各リポジトリの導入方法を記載します  

## CentOS
### remi リポジトリの導入
remi リポジトリの導入有無を確認し、導入されていなければ以下で導入します  
```
$ rpm -q remi-release
パッケージ remi-release はインストールされていません。
```
  
[CentOS6]
```
$ sudo rpm --import http://rpms.famillecollet.com/RPM-GPG-KEY-remi
$ sudo rpm -ivh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
```
  
[CentOS5]
```
$ sudo rpm --import http://rpms.famillecollet.com/RPM-GPG-KEY-remi
$ sudo rpm -ivh http://rpms.famillecollet.com/enterprise/remi-release-5.rpm
```

なお、remi リポジトリ導入後はyumにて自動探索されるようになります。
　（yum saerch で remi リポジトリも探しにいきます）
　各種リポジトリ混在でアプリを導入すると、バージョンが混乱し、他のアプリが
　インストールできなくなる可能性があるため、利用するときのみ有効にする運用が
　ベターです。よって自動探索されないよう無効化しておきます。

　リポジトリファイルのバックアップ
　$ locate remi.repo
　/etc/yum.repos.d/remi.repo
　$ sudo cp -p /etc/yum.repos.d/remi.repo /etc/yum.repos.d/remi.repo_YYYYMMDD
　$ locate epel.repo
　/etc/yum.repos.d/epel.repo
　$ sudo cp -p /etc/yum.repos.d/epel.repo /etc/yum.repos.d/epel.repo_YYYYMMDD

　リポジトリの無効化
　$ sudo sed -e 's/enabled\=1/enabled\=0/' -i /etc/yum.repos.d/remi.repo
　$ sudo sed -e 's/enabled\=1/enabled\=0/' -i /etc/yum.repos.d/epel.repo
　$ grep enabled /etc/yum.repos.d/remi.repo
　$ grep enabled /etc/yum.repos.d/epel.repo
　すべての enable が 0 になっていることを確認する


## dotdeb リポジトリの導入
導入には dotdeb リポジトリが必要です  
```
$ sudo sh -c 'echo "deb http://packages.dotdeb.org wheezy all" > /etc/apt/sources.list.d/dotdeb.list'
    sudo sh -c 'echo "deb-src http://packages.dotdeb.org wheezy all" >> /etc/apt/sources.list.d/dotdeb.list'
    cd /tmp
    wget http://www.dotdeb.org/dotdeb.gpg
    sudo apt-key add dotdeb.gpg
