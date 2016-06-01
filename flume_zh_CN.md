Hadoop被设计用来处理很大量的数据。通常认为这些数据已经存储在HDFS，或者可以大量复制。然而，很多系统不满足这些假设。这些系统产生大量的数据流需要使用Hadoop结构化、存储、分析，Apache Flume就是被设计用来做这些工作的。

Flume被设计用来将大量数据驱动的数据传入Hadoop，典型应用场景是使用Flume收集银行web服务器的日志，然后将这些日志通常新的汇总文件传入到HDFS处理。通常的传输目的地(在Flume中的sink)是HDFS。然而，Flume足够灵活也能够写入到其他系统，例如HBase和Solr。

为了使用Flume，需要运行Flume _agent_端，这是一个Java的常驻进程，运行_sources_和_sinks_，连接_channels_。Flume中的_sources_产生_events_并将它们传送到_channel_，_channel_会在存储这些_events_直到它们被送到sink中。可以认为_source-channel-sink_结合是一个基本的Flume组成部分。

Flume的安装由收集分布式拓扑结构中运行的客户端组成。处于系统边缘的客户端（例如web服务器）收集数据，转发到负责汇总的客户端，最后存储到最终目的地。指定的_sources_和_sinks_客户端被配置用来运行收集工作，实际上使用Flume就是将这个配置放到一起的实践。本文将描述如何搭建Flume拓扑作为Hadoop生态圈的一部分

# 安装Flume

从[官网](http://flume.apache.org/download.html)选择一个稳定版本的可执行压缩包下载Flume，在合适的位置解压tar包：
```
% tar xzf apache-flume-x.y.z-bin.tar.gz
```
配置环境变量：
```
% export FLUME_HOME=~/sw/apache-flume-x.y.z-bin
% export PATH=$PATH:$FLUME_HOME/bin
```
Flume客户端可以使用`flume-ng`命令启动，如下所述。

# 一个例子

为了显示Flume如何工作，让我们从以下设置开始：

1. 追踪本地文件目录的新文本文档
1. 发送文件新增的每一行到数据流

现在手动增加文件，但很容易假设一个进程（例如web服务器）不断产生新文件需要被Flume摄取。在生产环境中，不仅仅是记录文件，还需要通过后来的处理将这些内容写入到HDFS——下文会详述。

在本例中，Flume客户端运行一个单独的_source-channel-sink_，通过一个Java properties文件配置。配置文件决定了使用_sources_的类型、_sinks_和_channels_，它们是互相关联的。如下例所示：
```
agent1.sources = source1
agent1.sinks = sink1
agent1.channels = channel1
agent1.sources.source1.channels = channel1
agent1.sinks.sink1.channel = channel1
agent1.sources.source1.type = spooldir
agent1.sources.source1.spoolDir = /tmp/spooldir
agent1.sinks.sink1.type = logger
agent1.channels.channel1.type = file
```
客户端的层次结构属性名在最顶端
