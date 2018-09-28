# Release Notes 
## v0.82(2018-09-28)
[arkcontrol_v0.82-alpa.tar.gz](http://mirror.cloud-ark.com/public_package/release/arkcontrol.tar.gz)

### 新特性
- 支持内网网段不为10、192、172开头的ip


### BugFix
- ES安装：修复重复安装时，没有判断data文件夹是否存在的bug
- ES版本判断：修复比较字符串的bug，改为大小版本判断
- 优化备份展示：备份任务->定时备份任务，已备份->已开启，未备份->未开启
- 主机录入：修复防火墙状态漏判断的问题


## v0.81（2018-09-27）

### 下载
[arkcontrol_v0.81-alpa.tar.gz](http://mirror.cloud-ark.com/public_package/release/arkcontrol.20180926.tar.gz)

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