
###VirtualBox
<https://www.virtualbox.org/>

###Vagrant
#####インストール
<https://www.vagrantup.com/>

#####Vagrant設定
box作成

Vagrantfile編集
ホスト-ゲスト間の共有ディレクトリ設定
```
   #config.vm.synced_folder <host_dir_path>, <guest_dir_path>
   config.vm.synced_folder "../vagrant_share", "/share"
```
メモリサイズ設定
```
   config.vm.provider "virtualbox" do |vb|
     vb.memory = "2048"
   end
```
ノードとして定義
```
   config.vm.define :spark_test do |node|
     node.vm.box = "centos65"
   end   
```

仮想マシン起動
```
   $ vagrant up spark_test
```

ssh-config追加
```
   $ vagrant ssh-config >> ~/.ssh/config
```

 - 仮想マシンに接続
   $ vagrant ssh
   または
   $ ssh spark_test


#仮想マシン追加設定
 - wgetインストール
   $ sudo yum install wget

 - sudo設定　※最初できたのにできなくなったので設定
   # echo 'vagrant ALL=NOPASSWD:ALL' > /etc/sudoers.d/vagrant
   # chmod 440 /etc/suduers.d/vagrant

 - timezone設定
   # cp -p /usr/share/zoneinfo/Japan /etc/localtime

 - locale設定
   # yum install glibc-common
   # vi /etc/sysconfig/i18n

   ------------------------
   LANG="ja_JP.UTF-8"
   ------------------------

#Python
 - デフォルトでインストールされている
 - pipインストール
   # yum install python-pip

 - python-develインストール（pipでパッケージインストールする際に必要になる）
   # yum install python-devel

 - パッケージ追加
   # pip install numpy

#Java
 - jdkダウンロード

 - jdkインストール
   $ sudo yum localinstall /share/jdk-8u25-linux-x64.rpm

#Hadoop(CDH5)
 - CDH5のリポジトリ追加
   $ wget http://archive.cloudera.com/cdh5/redhat/6/x86_64/cdh/cloudera-cdh5.repo
   $ mv cloudera-cdh5.repo /etc/yum.repos.d/
   $ sudo rpm --import http://archive.cloudera.com/cdh5/redhat/6/x86_64/cdh/RPM-GPG-KEY-cloudera

 - Hadoopインストール（擬似分散モード）
   $ sudo yum install hadoop-conf-pseudo

 - hosts編集
   $ sudo vi /etc/hosts
   127.0.0.1 localhost <...略...> の末尾に[hostname]を追加

 - HDFSのフォーマット
   $ sudo su - hdfs
   $ hdfs namenode -format

 - Hadoop起動
   $ for x in `cd /etc/init.d ; ls hadoop-hdfs-*` ; do sudo service $x start ; done

 - HDFSの初期設定
   $ sudo /usr/lib/hadoop/libexec/init-hdfs.sh

 - 確認
   $ hadoop fs -ls /

 - Hadoop用スクリプトを配備
   $ sudo /etc/hadoop/script
   $ sudo vi /etc/hadoop/script/hadoop.sh

   ----------------------------------------------------------
   #!/bin/sh

   SERVICES=(\
	"hadoop-hdfs-namenode"           \
 	"hadoop-hdfs-secondarynamenode"  \
 	"hadoop-hdfs-datanode"           \
 	"hadoop-yarn-resourcemanager"    \
 	"hadoop-yarn-nodemanager"        \
 	"hadoop-mapreduce-historyserver" \
   )

   if [ $# -eq 1 ]; then
       if [ $1 = "start" -o $1 = "status" ]; then
       	   echo "Hadoop" $1
	       for i in `seq 0 1 5`
               do
		   service ${SERVICES[$i]} $1
               done
       elif [ $1 = "stop" ]; then
           echo "Hadoop" $1
               for i in `seq 5 -1 0`
               do
	           service ${SERVICES[$i]} $1
               done
       fi
   fi

   exit 0
   ----------------------------------------------------------

#Hive
 - Hiveインストール
 　$ sudo yum install hive

 - metastoreディレクトリのパーミション
   $ sudo chmod 777 /var/lib/hive/metastore


#Spark
 - Sparkインストール
   $ sudo yum install spark-core
   $ sudo yum install spark-master
   $ sudo yum install spark-worker
   $ sudo yum install spark-history-server
   $ sudo yum install spark-python

 - spark-shellのメッセージレベルをINFO->WARNに変更
   $ sudo cp -p /etc/spark/conf/log4j.properties.template /etc/spark/conf/log4j.properties
   $ vi /etc/spark/conf/log4j.properties
   ----------------------------------------------------------
   #log4j.rootCategory=INFO, console
   log4j.rootCategory=WARN, console
   ----------------------------------------------------------
