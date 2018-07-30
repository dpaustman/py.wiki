oo
https://blog.csdn.net/lixucpf/article/details/18314409
mysqldump -udbadmin -pD@#evc657x --default-character-set=utf8 --opt --master-data=1 --single-transaction ctservice serviceinfo  > /clouddragonData/0711.sql

old 10.21.139.154   grant replication slave on *.* to repl_opsdev@'10.21.139.133' identified by 'y89Gp$Dza1';flush privileges;
new 10.21.139.133

grant replication slave on *.* to repl_opsdev@'10.21.139.154' identified by 'y89Gp$Dza1';flush privileges;
grant replication slave on *.* to repl_opsdev@'10.21.139.133' identified by 'y89Gp$Dza1';flush privileges;

CHANGE MASTER TO MASTER_LOG_FILE='master-bin.000017', MASTER_LOG_POS=120;

more wenjian


stop slave;
CHANGE MASTER TO MASTER_HOST='10.21.139.154',MASTER_USER='repl_opsdev', MASTER_PASSWORD='y89Gp$Dza1', MASTER_PORT=3306,MASTER_LOG_FILE='master-bin.000012', MASTER_LOG_POS=120;
start slave;

show slave status\G
 


把MySQL设置为只读
mysql> show global variables like "%read_only%";
mysql> flush tables with read lock;
mysql> set global read_only=1;
mysql> show global variables like "%read_only%";


将MySQL从只读设置为读写状态的命令：
mysql> unlock tables;
mysql> set global read_only=0;

导出数据
mysqldump -udbadmin -pD@#evc657x --default-character-set=utf8 --opt --master-data=1 --single-transaction --flush-logs --all-databases  > cmdb.sql

grant replication slave on *.* to repl_opsdev@'100.101.7.28' identified by 'y89Gp$Dza1';flush privileges;

CHANGE MASTER TO MASTER_LOG_FILE='master-bin.000146', MASTER_LOG_POS=120;

新库主
stop slave;
CHANGE MASTER TO MASTER_HOST='100.121.9.212',MASTER_USER='repl_opsdev', MASTER_PASSWORD='y89Gp$Dza1', MASTER_PORT=3306,MASTER_LOG_FILE='master-bin.000146', MASTER_LOG_POS=120;
start slave;

旧库主
grant replication slave on *.* to repl_opddev@'100.101.7.28' identified by 'y89Gp$Dza1';flush privileges;
grant replication slave on *.* to repl_opddev@'100.101.7.11' identified by 'y89Gp$Dza1';flush privileges;

新库备
stop slave;
CHANGE MASTER TO MASTER_HOST='100.101.7.28',MASTER_USER='repl_opddev', MASTER_PASSWORD='y89Gp$Dza1', MASTER_PORT=3306,MASTER_LOG_FILE='master-bin.000008', MASTER_LOG_POS=120;
start slave;

廊坊AB两个应用、

数据迁移完后；

备节点：
flush logs;
show master status\G

主节点
stop slave;
CHANGE MASTER TO MASTER_HOST='100.101.7.11',MASTER_USER='repl_opddev', MASTER_PASSWORD='y89Gp$Dza1', MASTER_PORT=3306,MASTER_LOG_FILE='master-bin.000008', MASTER_LOG_POS=120;
start slave;

master-bin.000008从备节点获取

