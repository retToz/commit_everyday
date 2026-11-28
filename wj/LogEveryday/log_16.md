> # 注解相关
> 
> 
> bean：@RestController @Service @Repository @component
> 装配: @Autowire (注入属性，注入构造，注入方法) //spring提供
>       @Resource(name="") //属于JavaEE规范
> 多实例标识：@Qualifier + @Autowire指定类
>           @Resource 直接名称
> 
> 
> # SQL相关：
> -- 创建数据库
create database if not exists db03 default charset utf8mb4;
create database if not exists db04 default charset utf8mb4;

-- 查看数据库
show databases;
show schemas;

-- 切换数据库
use db03;

-- 查看当前数据库
select database();
select schema();

-- 删除数据库
drop database db03;
drop schema db03;

-- -----------------------------DDL 表操作--------------------------------
-- 建表
drop table if exists user;
create table user(
id int primary key auto_increment comment "唯一标识", -- 主键约束  自动增长
username varchar(50) not null unique comment "用户名", -- 非空唯一
name varchar(10) not null comment "姓名",
age int not null comment "年龄",
gender varchar(1) default '男' comment "性别"
)comment "用户信息表";

select * from user;

-- 查表
show tables;  -- 查看有什么表
desc user;  -- 查看表结构
show create table user;  -- 查看建表代码

-- 修改表
alter table user add create_date int unsigned comment "创建时间"; -- 添加
alter table user modify create_date datetime; -- 修改字段类型
alter table user change create_date entry_date datetime comment "进入时间"; -- 替换字段，必须重新名称和指定类型，约束可选
alter table user drop column entry_date; -- 删除字段
alter table user rename to user1;  -- 修改当前表名 user -> user1

drop table if exists user; -- 删表

-- ------------------------------DML 表操作--------------------------------
-- 插入
insert into user (id, username, name, age, gender) value (),();  -- 插入指定字段值，可多插入
insert into user values (),();  -- 全插入，可插入多条数据
-- now()方法可以记录当前时间，配合datetime使用