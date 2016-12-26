# 下载mondrian并修改文件
1. 从mondrian [git库](https://github.com/pentaho/mondrian) 获取完整代码
2. mondrian库切换到3.11分支，`git checkout -b local_3.11 remotes/origin/3.11`
3. 根据[参考资料](https://github.com/pentaho/mondrian/pull/480/files)，修改文件，修改3个文件，新增1个文件，文件目录可能略有不同

# build修改后的mondrian
1. 下载[ant](http://ant.apache.org/)，配置环境变量
2. 在`mondrian`目录下执行`ant jar`构建，注：此命令需要连接大量国外URL，国内无法直连
3. 默认情况下，`ant jar`报错，核心错误提示为 `pentaho oss-licenses;6.0-SNAPSHOT NOT FOUND`
4. 因构建过程中使用到的[依赖](http://nexus.pentaho.org/content/groups/omni/pentaho/oss-licenses/)，没有默认的`6.0-SNAPSHOT`
5. 在当前路径下使用`grep "6.1-SNAPSHOT" ./* -R`，得出实际使用的配置文件为`./build.properties`，将其中所有的`6.1-SNAPSHOT`修改为`6.0-SNAPSHOT`
6. 重新执行`ant jar`，成功，生成`./lib/mondrian.jar`