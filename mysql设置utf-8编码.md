
修改/etc/mysql/my.cnf

注意: 5.1版本在mysqld下设置default-character-set=utf8, 5.5的设置变了, 我使用的环境是mysql 5.5

[client] 
default-character-set=utf8
 
[mysqld]
character-set-server=utf8
init_connect='SET NAMES utf8'
 
 
[mysql]
default-character-set=utf8


------------

同时加上如下语句：

mysql_query(“set names utf8″);