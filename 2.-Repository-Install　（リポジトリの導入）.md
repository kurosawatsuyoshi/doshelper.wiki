各OSで redis をパッケージインストールするには、各種リポジトリの導入が必要となります  
以下に各リポジトリの導入方法を記載します  

## CentOS / Fedora 系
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

### 自動探索の無効化
remi リポジトリ導入後は、yum で自動探索されるようになりますが、リポジトリが混在するとバージョンの依存関係が発生して、他のアプリがインストールできなくなるケースが生じます  
よって利用時のみ有効にするため、自動探索を無効化します(--enabledrepoで有効化)  
```
$ locate remi.repo
/etc/yum.repos.d/remi.repo
$ sudo cp -p /etc/yum.repos.d/remi.repo /etc/yum.repos.d/remi.repo_YYYYMMDD
$ locate epel.repo
/etc/yum.repos.d/epel.repo
$ sudo cp -p /etc/yum.repos.d/epel.repo /etc/yum.repos.d/epel.repo_YYYYMMDD

$ sudo sed -e 's/enabled\=1/enabled\=0/' -i /etc/yum.repos.d/remi.repo
$ sudo sed -e 's/enabled\=1/enabled\=0/' -i /etc/yum.repos.d/epel.repo
```
以下で、enable がすべて 0 になっていることを確認します  
```
$ grep enabled /etc/yum.repos.d/remi.repo
$ grep enabled /etc/yum.repos.d/epel.repo
```

## Debian / Ubuntu 系
### dotdeb リポジトリの導入
Debian系で redis を導入するには dotdeb リポジトリが必要です  
```
$ sudo sh -c 'echo "deb http://packages.dotdeb.org wheezy all" > /etc/apt/sources.list.d/dotdeb.list'
$ sudo sh -c 'echo "deb-src http://packages.dotdeb.org wheezy all" >> /etc/apt/sources.list.d/dotdeb.list'
$ cd /tmp
$ wget http://www.dotdeb.org/dotdeb.gpg
$ sudo apt-key add dotdeb.gpg
```
