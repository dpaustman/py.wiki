oo
https://blog.csdn.net/lixucpf/article/details/18314409
insert into auth_sys_role(gmt_create,gmt_modified,user_id,sys_role) values(now(),now(),'f3baf1fee61d45569e075e8d3c1f97ce','ADMIN');
ALTER TABLE `auth_sys_role`
MODIFY COLUMN `user_id`  varchar(128) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL COMMENT '用户id' AFTER `gmt_modified`;

alter table scene_mng add `is_docker` CHAR(1) NULL DEFAULT 'N' COMMENT '是否为容器部署（是Y；否N）',
add `zone` VARCHAR(8) NULL DEFAULT NULL COMMENT '区域（通用区GENERAL；绿区GREEN；黄区YELLOW；蓝区BLUE；外网OUTER）';
-- --------------------------------------------------------
-- 主机:                           10.64.164.82
-- 服务器版本:                        5.6.36-log - MySQL Community Server (GPL)
-- 服务器操作系统:                      Linux
-- HeidiSQL 版本:                  8.3.0.4833
-- --------------------------------------------------------

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET NAMES utf8mb4 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;

-- 导出  表 cmdb.docker_info_mng 结构
CREATE TABLE IF NOT EXISTS `docker_info_mng` (
  `id` bigint(11) NOT NULL AUTO_INCREMENT COMMENT '主键id',
  `docker_name` varchar(32) NOT NULL COMMENT '容器名称',
  `docker_image` varchar(128) NOT NULL COMMENT '容器镜像',
  `image_pull_policy` varchar(16) NOT NULL COMMENT '拉取规则',
  `resources` varchar(128) NOT NULL COMMENT '{"requests":{"memory":"1Gi","cpu":"1024m"},"limits":{"memory":"2Gi","cpu":"2048m"}}',
  `ports` varchar(128) NOT NULL COMMENT '[{"protocol":"TCP","containerPort":8080}]',
  `pod_name` varchar(64) NOT NULL COMMENT 'pod名称',
  `pod_namespace` varchar(32) NOT NULL COMMENT 'pod名称空间',
  `node_name` varchar(32) NOT NULL COMMENT '节点名称',
  `restart_policy` varchar(32) NOT NULL COMMENT '重启规则',
  `scheduler_name` varchar(32) NOT NULL COMMENT '调度器',
  `gmt_create` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `gmt_modified` datetime NOT NULL COMMENT '修改时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='容器信息管理表';

-- 数据导出被取消选择。
/*!40101 SET SQL_MODE=IFNULL(@OLD_SQL_MODE, '') */;
/*!40014 SET FOREIGN_KEY_CHECKS=IF(@OLD_FOREIGN_KEY_CHECKS IS NULL, 1, @OLD_FOREIGN_KEY_CHECKS) */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;

-- --------------------------------------------------------
-- 主机:                           10.64.164.82
-- 服务器版本:                        5.6.36-log - MySQL Community Server (GPL)
-- 服务器操作系统:                      Linux
-- HeidiSQL 版本:                  8.3.0.4833
-- --------------------------------------------------------

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET NAMES utf8mb4 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;

-- 导出  表 cmdb.docker_comp_relation 结构
CREATE TABLE IF NOT EXISTS `docker_comp_relation` (
  `id` bigint(11) NOT NULL AUTO_INCREMENT COMMENT '主键id',
  `docker_id` bigint(11) NOT NULL COMMENT '容器id',
  `business_id` bigint(11) NOT NULL COMMENT '业务id',
  `service_id` bigint(11) NOT NULL COMMENT '服务id',
  `comp_id` bigint(11) NOT NULL COMMENT '组件id',
  `env_id` bigint(11) NOT NULL COMMENT '环境id',
  `gmt_create` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `gmt_modified` datetime NOT NULL COMMENT '修改时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_docker_comp_env` (`docker_id`,`comp_id`,`env_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='容器组件关联表';

-- 数据导出被取消选择。
/*!40101 SET SQL_MODE=IFNULL(@OLD_SQL_MODE, '') */;
/*!40014 SET FOREIGN_KEY_CHECKS=IF(@OLD_FOREIGN_KEY_CHECKS IS NULL, 1, @OLD_FOREIGN_KEY_CHECKS) */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
ALTER table host_info_mng add stack_id VARCHAR(100) NULL DEFAULT NULL COMMENT 'fleet堆栈ID';