本文主要记录了安装[hadoop](http://hadoop.apache.org/)，[hive](http://hive.apache.org/)，[zookeeper](http://zookeeper.apache.org/)，[hbase](http://hbase.apache.org/)，[kylin](http://kylin.apache.org/)的整个过程，其中各软件的版本如下：
* hadoop-2.7.3.tar.gz
* apache-hive-2.1.1-bin.tar.gz
* hbase-1.2.4-bin.tar.gz
* zookeeper-3.4.9.tar.gz
* apache-hive-2.1.1-bin.tar.gz

直接在各官网下载较慢，可使用[中国互联网络信息中心开源镜](http://mirrors.cnnic.cn/apache/)寻找各软件

1. 操作系统使用的为`Ubuntu 14.04.4 LTS`，`java version`为`1.8.0_111`
1. MySQL使用操作系统自带的tasksel安装，版本号为`5.5.53-0ubuntu0.14.04.1`
1. 为避免权限问题，以下全部使用`root`用户执行
1. 各软件包均下载至`/usr/local/src`，为简便起见，均解压至`/usr/local/src`，例如`/usr/local/src/hadoop-2.7.3`

# 设置环境变量
## 设置JAVA相关环境变量
1. 下载jdk8，[地址](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)，此处以下载`jdk-8u111-linux-x64.tar.gz`为例
2. 将下载的`jdk-8u111-linux-x64.tar.gz`解压至`/usr/local/jdk1.8.0_111`
3. 在`/etc/profile`中增加
```shell
export JAVA_HOME=/usr/local/jdk1.8.0_111
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
```
执行`source /etc/profile`
## 设置各软件环境变量
# HDFS
```shell
export HADOOP_HOME=/usr/local/src/hadoop-2.7.3
export PATH=$PATH:$HADOOP_HOME/bin
export PATH=$PATH:$HADOOP_HOME/sbin
```



