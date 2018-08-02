```Xml

<?xml version="1.0" encoding="UTF-8"?>
<config>
<Sql>
		<socket>
			<name>标识名称(用于实例调用)</name>
			<type>mysql(类型)</type>
			<host>111.111.11.11(地址)</host>
			<port>3306(端口)</port>
			<user>username(用户)</user>
			<password>password(密码)</password> 
			<dbname>members_#{seq} (数据库名称,seq标识序列数据库，若无可为去除,seq也无需配置)</dbname>
			<seq>0,1</seq> 
		</socket> 
</Sql>

<NoSql>
	<socket>
		<name>searchplatform(名称)</name>
		<alias>platformES(别名用于实例调用)</alias>
		<type>es(类型)</type>
		<ip>10.111.111.1,10.111.111.2(地址)</ip>
	</socket> 
</NoSql>
</config>
```