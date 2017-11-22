============================searcher api=================================
------------固定字段------------
fl 需要返回的字段
count 返回条数
start 起始位置
order 排序,例如 order=field_asc 或者 order=field_desc 
 
showquery=true   调试模式，进行分数和语句解释

------------字段匹配------------

field=value 完全匹配
field=v1_v2 范围查询，必须数值且写入索引配置，表示查询field值为 大于v1 小于v2

------------特殊查询------------

search_dsl=查询语句，传入原生lucene查询语句

例如 search_dsl=(field:value OR field2:value2)
field匹配value 或者 field2匹配value2 

---------------------------------
facet与facet_ext特种参数，实现聚合查询 
使用例如：
facet=distinct_ro_seq:ro_seq
facet_ext=size:1,type:cardinality
size返回的分组数，type使用的函数
============================http put api=================================
code = encrypt(alias)
keycolumn       数据主键字段
updatecolumn    数据增量更新字段
instance        实例名称
fn_is_update=true    若传入该字段，则为局部更新，不传整体更新
========================================================================