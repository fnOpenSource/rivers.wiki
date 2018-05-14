1 **instances Config** 
 ** 固定字段 
|参数字段|作用         |示例   |
|instances|配置结点管理的实例(当前版本非自动化)|instance1,instance2|
```xml
#:1 do index 2 do rabitmq 4 do kafka ...
instance1:1,instance2:3,instance3,...
```

2 **Sql,Nosql and log Files** 
```xml
nosql_flow=nosql_flow.xml
sql_flow=sql_flow.xml
log=log4j.properties
```

3 **Http Search service and httpd read service** 
```xml
http_service_thread_pool=2000
http_service_port=8080
http_service_confident_port=8899
http_service_max_idle_time=20000

http_reader_thread_pool=500
http_reader_port=8081
http_reader_confident_port=8898
http_reader_max_idle_time=20000
```
4 **Instance Config Store position** 
```xml
zkhost=searchplatform08.idc1.fn:2288,searchplatform09.idc1.fn:2288,searchplatform10.idc1.fn:2288
zkConfigPath=/searchplatform/config2.0
zkConnectionTimeout=50000
```

5 **Job config** 
```xml
pool_size=10           //线程池大小
write_batch=false      //支持批量处理
run_environment=online //当前环境标识

#1 searcher service  2 writer service 4http reader service
service_level=1 
```