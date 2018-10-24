# Release Notes 

## v1.0.0-rc-community

### 下载
[arkcontrol_v1.0.0-rc-community.tar.gz](http://mirror.cloud-ark.com/public_package/release/v1.0.0-community/arkcontrol-v1.0.0-rc-community-linux-x86_64.tar.gz)

### 新特性
- 新增机器配置、用户交互参数检查 
- 支持部署Arkcontrol时指定安装目录
- 支持部署Arkcontrol时指定端口
- 新增数据同步功能: MySQL->MySQL
- 新增数据同步任务状态检测: 正常/延迟/错误
- 支持数据同步配置黑白名单,数据源,表重命名,列过滤,DDL过滤等参数
- 支持数据同步任务添加多个源库做高可用
- 支持部署MySQL时跳过失败步骤
- 支持MySQL集群/实例的清理
- 部署MySQL失败后,支持集群/实例的重新部署
- 新增MySQL还原任务状态展示
- 新增MySQL还原配置模板功能，支持自定义MySQL安装/启动/关闭命令
- 新增Arkagent logrotate功能

## 优化
- 默认端口修改: Deploy server[90,9090]改为[9527,9528], Arkcontrol server[80,8090]改为[13306,13307]
- 优化Arkcontrol目录结构
- 移除私有IP判断，部分内网机器配置了公网ip导致安装失败
- 优化Arkagent部分log输出

### 问题修复
- 解决慢查询中下划线使用错误导致pt工具找不到的问题
- 解决NC传输数据时遇到EOF中断的问题
- 解决部署Arkcontrol时漏安装pt工具的bug
- 修复MySQL/Elasticsearch/Grafana等僵尸进程存在时导致软件已安装的误报

## v0.82(2018-09-28)
[arkcontrol_v0.82-alpa.tar.gz](http://mirror.cloud-ark.com/public_package/release/v0.82-community/arkcontrol.tar.gz)

### BugFix
- ES安装：修复重复安装时，没有判断data文件夹是否存在的bug
- ES版本判断：修复比较字符串的bug，改为大小版本判断
- 优化备份展示：备份任务->定时备份任务，已备份->已开启，未备份->未开启
- 主机录入：修复防火墙状态漏判断的问题


## v0.81（2018-09-27）

### 下载
[arkcontrol_v0.81-alpa.tar.gz](http://mirror.cloud-ark.com/public_package/release/v0.81-community/arkcontrol.tar.gz)

### 新特性
- 录入
  * 支持主机录入、录入列表展示
- 部署
  * 支持MySQL模板参数配置、MySQL自动化部署
  * 支持部署列表展示
- 主机管理
  * 支持主机列表展示
- MySQL管理
  * 支持集群和实例的列表展示、详情展示
- 慢查询
  * 支持MySQL慢查询展示
- 巡检
  * 支持MySQL巡检
  * 支持主机巡检
- 备份
  * 支持MySQL备份、详情展示
- 用户管理
  * 支持用户信息增删改查
- 产品规划
  * 产品规划列表

### BugFix