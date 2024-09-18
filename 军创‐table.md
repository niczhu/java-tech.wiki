```sql
---- 军创活动
CREATE TABLE `t_jc_activity` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `name` varchar(64) NOT NULL comment '活动名称',
 `province` varchar(64) NOT NULL comment '活动地域-省',
 `city` varchar(64) NOT NULL comment '活动地域-市',
 `district` varchar(64) NOT NULL comment '活动地域-区',
 `address` varchar(64) NOT NULL comment '活动名称-详细地址',
 `type` varchar(64) NOT NULL comment '活动类型',
 `contact_name` varchar(64) NOT NULL comment '联系人姓名',
 `contact_mobile` varchar(64) NOT NULL comment '活动名称',
 `activity_date_time` datetime  NOT NULL comment '活动日期yyyy-MM-dd HH:mm:ss',
 `activity_detail` varchar(64) NOT NULL comment '活动详情',
 `activity_cover_url` varchar(256) NOT NULL comment '活动封面地址',
 `remark` varchar(256) DEFAULT NULL COMMENT '其它说明', 
 `pulish_status` varchar(8) default null comment '发布状态',
 `pulish_by` varchar(64) default null comment '发布人',
 `pulish_time` datetime datetime default null comment '发布时间',
  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 78 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创活动表'


```