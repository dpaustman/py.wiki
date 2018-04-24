oo
https://blog.csdn.net/lixucpf/article/details/18314409
insert into auth_sys_role(gmt_create,gmt_modified,user_id,sys_role) values(now(),now(),'f3baf1fee61d45569e075e8d3c1f97ce','ADMIN');
ALTER TABLE `auth_sys_role`
MODIFY COLUMN `user_id`  varchar(128) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL COMMENT '用户id' AFTER `gmt_modified`;