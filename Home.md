Welcome to the rivers wiki!

+1 安装部署zookeeper用于存储job数据
+2 把storeZkDataTemplate数据上传到zookeeper
+3 把zookeeper机器配置写入config.properties文件中，把storeZkDataTemplate存储的路径写入
+4 storeZkDataTemplate中配置好nosql_flow.xml与sql_flow.xml的数据源连接信息
+5 config.properties文件中instances配置实例，如test:1，test启动索引
+6 项目bulld出jar包，启动jar包 
