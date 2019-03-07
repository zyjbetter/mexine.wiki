creat database maa_db;  
drop database maa_db;  
use maa_db;  
show engine;   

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

