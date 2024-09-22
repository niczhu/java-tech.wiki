# 目录
- [培训](#培训)
- [园地](#园地)
- [风采-项目-活动](#风采-项目-活动)
- [联盟](#联盟)

# 培训
```sql
---- 培训管理-培训train
CREATE TABLE `t_jc_train` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `name` varchar(64) NOT NULL comment '培训名称',
 `province` varchar(64) NOT NULL comment '省名称',
 `province_code` varchar(64) NOT NULL comment '省编码',
 `city` varchar(64) NOT NULL comment '市名称',
 `city_code` varchar(64) NOT NULL comment '市编码',
 `district` varchar(64) NOT NULL comment '区名称',
 `district_code` varchar(64) NOT NULL comment '区编码',
 `address` varchar(128) NOT NULL comment '地址',
 `train_org` varchar(128) NOT NULL comment '培训机构',
 `train_time_start` datetime NOT NULL comment '培训时间开始时间',
 `train_time_end` datetime NOT NULL comment '培训时间结束时间',
 `train_type` varchar(64) DEFAULT NULL comment '培训类型',
 `cover_url` varchar(128) default null comment '封面url',
 `content` varchar(512) default null comment '培训内容介绍',
 `condition` varchar(512) default null comment '参与条件',
 `max_amount_person` int(11) default null comment '人数上限',
 `pulish_status` varchar(8) default null comment '发布状态',
 `pulish_by` varchar(64) default null comment '发布人',
 `pulish_time` datetime default null comment '发布时间',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创课程-训练表';

----课程管理-课程course
CREATE TABLE `t_jc_course` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 
 `train_id` bigint(20) NOT NULL comment '培训id',
 `name` varchar(64) NOT NULL comment '课程名称',
 
 `category` int(11) NOT NULL comment '分类',
 `effective_date_start` datetime NOT NULL comment '有效日期开始时间',
 `effective_date_end` datetime NOT NULL comment '有效日期结束时间',
 `course_desc` varchar(512) NOT NULL comment '课程介绍',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创课程-课程表';

----课程管理-大纲目录outline catalog
CREATE TABLE `t_jc_catalog` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 
 `train_id` bigint(20) default NULL comment '培训id',
 `course_id` bigint(20) NOT NULL comment '课程id',
 `name` varchar(64) NOT NULL comment '大纲名称',
 `sort` varchar(64) NOT NULL comment '大纲排序',
 `duration_second` int(11) NOT NULL comment '持续时长/分钟',
 `remark` varchar(128) NOT NULL comment '备注',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创课程管理-大纲目录表';


----课程管理-课时lesson
CREATE TABLE `t_jc_lesson` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 
 `train_id` bigint(20) default NULL comment '培训id',
 `course_id` bigint(20) NOT NULL comment '课程id',
 `catalog_id` bigint(20) NOT NULL comment '课大纲id',
 `name` varchar(64) NOT NULL comment '大纲名称',
 `sort` varchar(64) NOT NULL comment '大纲排序',
 `lesson_vedio_url` varchar(128) NOT NULL comment '课时视频地址url',
 `lesson_vedio_code` varchar(64) DEFAULT NULL comment '课时视频编码',
 `lesson_vedio_size` int(11) default null comment '课时视频大小',
 `duration_min` int(11) NOT NULL comment '持续时长/分钟',
 `remark` varchar(128) NOT NULL comment '备注',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创课程管理-课时表';

----培训-课程- 评论 opinion
CREATE TABLE `t_jc_opinion` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `train_id` bigint(20) default NULL comment '培训id',
 `course_id` bigint(20) NOT NULL comment '课程id',
 `lesson_id` bigint(20) NOT NULL COMMENT '课时id',
 `opinion_content` varchar(350) NOT NULL comment '评论内容',

 `review_by` varchar(32) default NULL comment '审核人',
 `review_time` datetime default NULL comment '审核时间',
 `review_status` varchar(8) default null comment '审核状态',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创课程管理-课程-评价表';

----培训-课程-学习进度 learner
CREATE TABLE `t_jc_learner` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `course_id` bigint(20) NOT NULL comment '课程id',
 `lesson_id` bigint(20) NOT NULL COMMENT '课时id',
 `learner_name` varchar(32) NOT NULL comment '学习人',

 `course_total_seconds` int(11) default NULL comment '课程总时长/秒',
 `learned_seconds` int(11) default NULL comment '已学习时长/秒',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创课程管理-课程-学习进度表';


```

# 园地
- 活动，载体，机构
- 一个活动由某个载体执行
- 一个载体归属一个机构
```sql
CREATE TABLE `t_jc_opt_org` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `opt_org_code` varchar(64) NOT NULL comment '运营机构编码',
 `opt_org_name` varchar(64) NOT NULL COMMENT '运营机构名称',
 `address` varchar(128) NOT NULL comment '地址',
 `contact_name` varchar(64) NOT NULL comment '联系人姓名',
 `contact_mobile` varchar(64) NOT NULL comment '联系人电话',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创园地-运营机构表';

CREATE TABLE `t_jc_carrier` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `name` varchar(64) NOT NULL comment '载体名称',
 `province_code` varchar(64) NOT NULL COMMENT '省编码',
 `province` varchar(64) NOT NULL comment '省名称',
 `city_code` varchar(64) NOT NULL COMMENT '市编码',
 `city` varchar(64) NOT NULL comment '市名称',
 `district_code` varchar(64) NOT NULL COMMENT '区编码',
 `district` varchar(64) NOT NULL comment '区名称',
 `address` varchar(128) NOT NULL comment '详细地址',
 `level` varchar(32) NOT NULL comment '认定级别',
 `carrier_type` varchar(32) NOT NULL comment '载体类型',
 `field_type` varchar(32) NOT NULL comment '行业类型',
 `service_type` varchar(32) NOT NULL comment '服务类型',
 `place_area_square` int(11) NOT NULL comment '场地面积平方',
 `settle_ratio` int(11) NOT NULL comment '入驻率',
 `opt_org_id` bigint(20) NOT NULL comment '运营机构ID',
 `contact_name` varchar(64) NOT NULL comment '联系人姓名',
 `contact_mobile` varchar(64) NOT NULL comment '联系人电话',
 `contact_mobile` varchar(64) NOT NULL comment '联系人电话',
 `longitude` varchar(16) NOT NULL comment '经度',
 `latitude` varchar(16) NOT NULL comment '纬度',
 `cover_url` varchar(128) NOT NULL comment '封面地址',
 `carrier_detail` text default null comment '载体简介',

 `Support_service` text default null comment '配置服务',
 `entry_condition` text default null comment '入驻条件',
 `Support_policy` text default null comment '政策配套',
 `park_view` text default null comment '园区风貌',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创园地-载体表';

CREATE TABLE `t_jc_park_activity` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `carrier_id` bigint(20) NOT NULL comment '载体ID',
 `name` varchar(64) NOT NULL COMMENT '活动名称名称',

 `province_code` varchar(64) NOT NULL COMMENT '省编码',
 `province` varchar(64) NOT NULL comment '省名称',
 `city_code` varchar(64) NOT NULL COMMENT '市编码',
 `city` varchar(64) NOT NULL comment '市名称',
 `district_code` varchar(64) NOT NULL COMMENT '区编码',
 `district` varchar(64) NOT NULL comment '区名称',
 `address` varchar(128) NOT NULL comment '详细地址', 

 `start_time` datetime NOT NULL comment '开始时间',
 `end_time` datetime NOT NULL comment '开始时间',

 `contact_name` varchar(64) NOT NULL comment '联系人姓名',
 `contact_mobile` varchar(64) NOT NULL comment '联系人电话',
 `activity_detail` text default NULL comment '联系人电话',

  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创园地-园区活动表';

```


# 风采-项目-活动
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
 `source` varchar(64) NOT NULL comment '来源',
 `cover_url` varchar(256) default NULL comment '封面地址',
 `show_content` text default null comment '风采内容',

 `pulish_status` varchar(8) default null comment '发布状态',
 `pulish_by` varchar(64) default null comment '发布人',
 `pulish_time` datetime default null comment '发布时间',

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
 `pulish_time` datetime default null comment '发布时间',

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
 `pulish_time` datetime default null comment '发布时间',
  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创活动表' ;
```

# 联盟
```sql

CREATE TABLE `t_jc_association` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键', 

 `name` varchar(64) NOT NULL comment '联盟名称',
 `type` varchar(32) NOT NULL comment '联盟类型',
 `post` varchar(64) NOT NULL comment '职务',
 `contact_name` varchar(64) NOT NULL comment '联系人姓名',
 `contact_mobile` varchar(64) NOT NULL comment '活动名称',

 `remark` varchar(256) DEFAULT NULL COMMENT '其它说明', 
 `pulish_status` varchar(8) default null comment '发布状态',
 `pulish_by` varchar(64) default null comment '发布人',
 `pulish_time` datetime default null comment '发布时间',
  `version` int(10) DEFAULT '0' COMMENT '版本号', 
  `created_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间', 
  `modified_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间', 
  `created_by` varchar(128) DEFAULT NULL COMMENT '创建人', 
  `modified_by` varchar(128) DEFAULT NULL COMMENT '修改人', 
  `delete_flag` smallint(6) DEFAULT '0' COMMENT '删除标识，1-删除，0-正常', 
  PRIMARY KEY (`id`) COMMENT '主键'
) ENGINE = InnoDB AUTO_INCREMENT = 1 DEFAULT CHARSET = utf8 COLLATE = utf8_bin COMMENT = '军创联盟' ;

```








































































































