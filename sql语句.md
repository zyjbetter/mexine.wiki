## 创建用户
creat user 'username@localhost' identified by 'root123';
CREATE USER '用户'@'主机' IDENTIFIED BY '密码';
这样创建的用户只有连接权限；
企业里创建用户一般是授权一个内网网段登录，最常见的网段写法有两种。 
方法1：172.16.1.%（%为通配符，匹配所有内容）。 
方法2：172.16.1.0/255.255.255.0，但是不能使用72.16.1.0/24，是个小遗憾。 

标准的建用户方法：

create user 'web'@'172.16.1.%' identified by 'web123';  

select user,host ,password from mysql.user;  
grant 权限 on 权限范围 to 用户 identified by '密码'；
grant select,drop,add,update,delete,creat  on clsn.* to 'root@localhost' identified by 'root123';  
权限范围：*.*(全库);clsn.*(单库);clsn.t1(单表)
## 操作数据库
creat database maa_db;  
drop database maa_db;  
use maa_db;  
show engine;   
## 操作表
1.alter table tb1 rename tb2;   
2.alter table tb1 modify name varchar(25);   
3.alter table tb1 change name name1 varchar(25) not null;   
4. alter table tb1 add column age int(10);   
5.alter table tb1 drop age;   
6.alter table tb1 drop foreign key tb_foreign;   
7.drop table tb1;  
8.delete from tb1;  
int:tiny small medium int big 12348  
float double decimal(m,d) 4,8,m+2  
year time date datetime timestamp 1 3 3 8 4  
char(m) varchar tinytext text mediumtext longtext m 实际长度加右面一个空格(255) 实际长度加右面1个空格(2^8)  实际长度加右面两个空格(2^16) 实际长度加右面3个空格(2^24)  实际长度加右面4个空格(2^32)
enum set  
/ %(余数)   
逻辑：&&  || xor  
按位：& | ^ <<  >> ~  
数学函数 
sqrt()
truncate(x,y)反回x截断成y位小数的结果，不考虑四舍五入 
abs()
exp()
floor()
mod(x,y)=x%y
rand()
round(a,b)保留b位小数
聚合函数
avg()
count()
max() min()
group_concat()
sum()
字符串函数
ASCII（str）
concat()
concat_ws(sep,s1,s2,s3)
insert()
## 改表DDL
alter table student add column class int(20);
alter table student drop column id;
alter table student add column id int(10) not null primary key auto_increment;
alter table student rename students;
desc students;
alter table students add column age int(10);
alter table students change column name stu_name varchar(15);
alter table students modify class char(10);
## DML
insert into 