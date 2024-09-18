```sql
CREATE TABLE `t_xxxx` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 
  

  `remark` varchar(256) DEFAULT NULL COMMENT '备注', 
  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 78 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = 'xxx表'

```