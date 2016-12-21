# MySQL数据库相关
## 定义数据库
    `CREATE DATABASE `real_estate_market` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;`
## 首先定义三个表（使用SQLAlchemy ORM），分别表示新房信息(rem_new_house_infos)、二手房信息(rem_old_house_infos)、租房信息(rem_rent_house_infos)，最终表定义如下：
### 新房信息(rem_new_house_infos)表结构定义：
    `CREATE TABLE `rem_new_house_infos` (
      `rnhi_id` int(11) NOT NULL AUTO_INCREMENT,     
      `rnhi_city` varchar(20) DEFAULT NULL,       
      `rnhi_district` varchar(20) DEFAULT NULL,
      `rnhi_block` varchar(20) DEFAULT NULL,
      `rnhi_neighbourhood` varchar(20) DEFAULT NULL,
      `rnhi_price` int(11) DEFAULT NULL,
      `rnhi_size` decimal(5,2) DEFAULT NULL,
      `rnhi_type` varchar(40) DEFAULT NULL,
      `rnhi_floor` varchar(40) DEFAULT NULL,
      `rnhi_direction` varchar(10) DEFAULT NULL,
      `rnhi_metro` varchar(100) DEFAULT NULL,
      `rnhi_uri` varchar(60) DEFAULT NULL,
      `rnhi_time` varchar(10) DEFAULT NULL,
      `rnhi_create_time` datetime DEFAULT NULL,
      `rnhi_update_time` datetime DEFAULT NULL,
      PRIMARY KEY (`rnhi_id`),
      KEY `ix_rem_new_house_infos_rnhi_create_time` (`rnhi_create_time`),
      KEY `ix_rem_new_house_infos_rnhi_update_time` (`rnhi_update_time`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8`
### 二手房信息(rem_old_house_infos)表结构定义：
    `CREATE TABLE `rem_old_house_infos` (
      `rohi_id` int(11) NOT NULL AUTO_INCREMENT,
      `rohi_city` varchar(20) DEFAULT NULL,
      `rohi_district` varchar(20) DEFAULT NULL,
      `rohi_block` varchar(20) DEFAULT NULL,
      `rohi_neighbourhood` varchar(20) DEFAULT NULL,
      `rohi_price` int(11) DEFAULT NULL,
      `rohi_size` decimal(5,2) DEFAULT NULL,
      `rohi_type` varchar(40) DEFAULT NULL,
      `rohi_floor` varchar(40) DEFAULT NULL,
      `rohi_direction` varchar(10) DEFAULT NULL,
      `rohi_metro` varchar(100) DEFAULT NULL,
      `rohi_uri` varchar(60) DEFAULT NULL,
      `rohi_time` varchar(10) DEFAULT NULL,
      `rohi_create_time` datetime DEFAULT NULL,
      `rohi_update_time` datetime DEFAULT NULL,
      PRIMARY KEY (`rohi_id`),
      KEY `ix_rem_old_house_infos_rohi_create_time` (`rohi_create_time`),
      KEY `ix_rem_old_house_infos_rohi_update_time` (`rohi_update_time`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8`
### 租房信息(rem_rent_house_infos)表结构定义：
    `CREATE TABLE `rem_rent_house_infos` (
      `rrhi_id` int(11) NOT NULL AUTO_INCREMENT,
      `rrhi_city` varchar(20) DEFAULT NULL,
      `rrhi_district` varchar(20) DEFAULT NULL,
      `rrhi_block` varchar(20) DEFAULT NULL,
      `rrhi_neighbourhood` varchar(20) DEFAULT NULL,
      `rrhi_price` int(11) DEFAULT NULL,
      `rrhi_size` decimal(5,2) DEFAULT NULL,
      `rrhi_type` varchar(40) DEFAULT NULL,
      `rrhi_floor` varchar(40) DEFAULT NULL,
      `rrhi_direction` varchar(10) DEFAULT NULL,
      `rrhi_metro` varchar(100) DEFAULT NULL,
      `rrhi_uri` varchar(60) DEFAULT NULL,
      `rrhi_time` varchar(10) DEFAULT NULL,
      `rrhi_create_time` datetime DEFAULT NULL,
      `rrhi_update_time` datetime DEFAULT NULL,
      PRIMARY KEY (`rrhi_id`),
      KEY `ix_rem_rent_house_infos_rrhi_create_time` (`rrhi_create_time`),
      KEY `ix_rem_rent_house_infos_rrhi_update_time` (`rrhi_update_time`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8`
### 爬取结果存放在MySQL数据库中
![MySQL Result](https://github.com/qingfulishang/real_estate_market/blob/master/img/Screen%20Shot%202016-12-21%20at%2011.39.30%20AM.png).