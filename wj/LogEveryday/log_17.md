> # 做了什么？
> 1.db层:
> - 主要学习了数据库语法
>   - where and or 
>   - CRUD: select xx from table; delete from table where xx; insert into table() values(); update table set
>   - group by --分组，随后select只能查询分组字段和使用聚合函数
>   - order by --排序 //desc降序，默认升序asc
>   - limit a,b --查询从a索引，b长度的分页数据
>   - 模糊查询：_模糊匹配1个字符，%模糊匹配任意个字符

> 2.mybatis
>   - 预定义参数化sql：使用占位符#{} 而不是${}，#安全性和效率更高
>   - 多参数注入时使用@param，基于官方搭建的springboot项目可以不用
>   - yml配置替代properties
>   - xml配置替代冗余注解，默认与mapper层对应，否则需要修改配置信息
>   - xml文件中id="method"，namespace和resultType等信息引用使用