# 培训
```sql
----课程管理-大纲outline
CREATE TABLE `t_jc_outline` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `name` varchar(64) NOT NULL comment '大纲名称',
 `order_by` varchar(64) NOT NULL comment '大纲排序',
 `duration_min` varchar(64) NOT NULL comment '持续时长/分钟',
 `remark` varchar(128) NOT NULL comment '备注',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创课程大纲表'

```


# 风采/项目/活动
```sql
----军创风采show
CREATE TABLE `t_jc_show` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `name` varchar(64) NOT NULL comment '风采名称',
 `province` varchar(64) NOT NULL comment '项目-省',
 `city` varchar(64) NOT NULL comment '项目-市',
 `district` varchar(64) NOT NULL comment '项目-区',
 `of_group` varchar(64) not NULL comment '单位名称',
 `authen` varchar(32) default null comment '作业',
 `from` varchar(64) NOT NULL comment '来源',
 `cover_url` varchar(256) default NULL comment '封面地址',
 `show_content` text default null comment '风采内容',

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
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创风采表'


---- 军创项目
CREATE TABLE `t_jc_project` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `name` varchar(64) NOT NULL comment '项目名称',
 `province` varchar(64) NOT NULL comment '项目-省',
 `city` varchar(64) NOT NULL comment '项目-市',
 `district` varchar(64) NOT NULL comment '项目-区',
 `address` varchar(64) NOT NULL comment '项目-详细地址',
 `project_domain` varchar(64) NOT NULL comment '项目领域',
 `type` varchar(64) default NULL comment '项目类型',
 `project_labels` varchar(256) default NULL comment '项目标签',

 `of_group` varchar(64) default NULL comment '所属单位组织',
 `creator_name` varchar(64) default NULL comment '创始人姓名',
 `creator_mobile` varchar(64) default NULL comment '创始人联系方式',
 `finance_type` varchar(64) default NULL comment '融资方式',
 `finance_amount` varchar(64) default NULL comment '创始人联系方式',
 `activity_cover_url` varchar(256) DEFAULT NULL comment '封面地址',
 `project_abstract`  varchar(128) NOT NULL comment '项目摘要',
 `copy_right` varchar(256) not null comment '知识产权情况',
 `market` varchar(256) not null comment '市场情况',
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
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创项目表'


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
 `activity_cover_url` varchar(256) default NULL comment '活动封面地址',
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
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创活动表' ;


```