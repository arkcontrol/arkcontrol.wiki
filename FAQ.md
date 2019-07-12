[TOC]

- [支持的os](#支持的os）

# Arkcontrol产品

# 支持的OS
- Centos6.X
- Centos7.X

### 1. 尽量使用Chrome浏览器``````
目前前端开发测试仅在Chrome上进行，不保证兼容所有浏览器

### 2. (important) v1.4.0-beta版本，由于配置库中缺失slowlog_comment数据库，影响慢查询功能

对于新安装的v1.4.0-beta版本，可能Arkcontrol的配置数据库中，缺失slowlog_comment数据库，导致慢查询功能受到影响。具体修复方式如下：

```
create database slowlog_comment;
use slowlog_comment;
CREATE TABLE `checksum_comment` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '自增ID',
  `checksum` bigint(20) unsigned NOT NULL,
  `sample` text NOT NULL,
  `cluster_name` varchar(64) NOT NULL DEFAULT '' COMMENT '集群名称',
  `instance_name` varchar(64) NOT NULL DEFAULT '' COMMENT '实例名称',
  `comments` text NOT NULL COMMENT '评论信息',
  `reviewed_by` varchar(64) DEFAULT NULL,
  `status` tinyint(4) NOT NULL DEFAULT '1' COMMENT '评论状态 1 待分析 2 分析中 3 待上线 4 已上线 5 重分析 6 已解决',
  `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '插入时间',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 3. (important) v1.4.0-beta版本的出现问题，arkit支持审核阿里云的rds时，需要修改三张表的ip字段，sql语句如下：
```
alter table arkit.arkit_check_order change column ip ip varchar(300) not null default '';
alter table arkit.arkit_record change column ip ip varchar(300) not null default '';
alter table arkit.arkit_srcdb_cnf change column ip ip varchar(300) not null default '';
```

### 4. 部署页面90端口无法访问
- 检查是否是云主机  
是否是在云主机上搭建，本地访问云主机的话，需要用公网ip访问（注：产品使用中录入同一网段主机时，填写云主机的内网ip）
- 判断防火墙是否关闭

### 5. ES版本支持
如果采用已有的ES，目前只支持5.X，不支持最新的6.X

### 6. (important)部署执行路径
不要在用户目录下执行部署程序。  
因为ES默认采用ark用户安装，有可能因为ark用户没有目录的权限导致ES启动失败。建议在一个所有用户都有rx权限的目录下执行安装部署。

### 7. (important)备份任务没有运行
确保备份机器与要备份实例不在同一台机器上(避免机器挂掉无法恢复时,备份集也丢掉)

### 8. 关闭防火墙
ip:90无法访问时，尝试关闭防火墙。  
并在本机尝试telnet ip 90，查看服务是否正常

### 9. 重新部署时端口被占用的问题
在deploy-server目录下执行
```
 ./nginx-1.8.0/nginx_conf/sbin/nginx -p ./nginx-1.8.0/nginx_conf/ -s stop
```
### 10. 主机录入ssh账号权限问题
root或者其他免密sudo的账号都可以

### 11. 主机录入时遇到创建路径失败的问题
确保录入的ssh用户具有免密的sudo权限
```
${user}        ALL=(ALL)       NOPASSWD: ALL
```
备注：${user} 其中的user是录入时，填入的SSH用户名称。

修改下  /etc/sudoers 文件,注释掉 Defaults requiretty 这行即可

### 12. init system properties failed
init system properties failed, exit status 255, source="es/step.go:41"
在download/monitor/conf/ini_sys_properties.sh 手动执行以下这个sh，查看shell的输出结果，一般会提示unkown key，是因为文件（/etc/sysctl.conf）之前就存在脏数据，将不正确的key注释掉即可。

### 13. 安装mysql的rpm时依赖libaio.so.1,有的需要手动安装一下
yum install -y libaio.so.1

### 14. (important)Arkcontrol手动关闭和启动
1.4.0版本及以后在Arkcontrol/bin有对应的起/停脚本,执行即可
之前版本需要手动执行
#### 关闭:
1. 关闭 acme-server
```
ps -ef | grep acme-server
kill -9  acme-server的PID
```
2. 关闭nginx

```
#进入 arkcontrol 目录(解压arkcontrol.tar.gz的目录)下
./nginx-1.8.0/nginx_conf/sbin/nginx -p ./nginx-1.8.0/nginx_conf/ -s stop
```
3. 停止配置库
```
登陆配置库执行
mysql> shutdown;
```
4. 停止ES
```
# 到配置的Agent安装路径下的elasticsearch/es-5.6.9,执行
./stop.sh 
```
5. 停止grafana
```
# 到配置的Agent安装路径下的grafana-5.2.1,执行
./stop.sh 
```
#### 启动

1. 启动配置库(端口根据用户设置调整)
```
# 在用户安装Arkcontrol的目录下执行(或者补充路径)
nohup Arkcontrol/software/mysql/arkdb/3306/private/bin/mysqld_safe --defaults-file=Arkcontrol/software/mysql/arkdb/3306/etc/my.cnf &
# 旧版本如果配置库实例不在Arkcontrol下,则安装在用户设置的agent安装路径下
# 根据配置情况调整目录即可
```
2. 启动acme-server

```
#到arkcontrol/download目录下,后台运行acme-server
./acme-server &
```
3. 启动nginx
进入 arkcontrol 目录(解压arkcontrol.tar.gz的目录)下
```
./nginx-1.8.0/nginx_conf/sbin/nginx -p ./nginx-1.8.0/nginx_conf/
```
4. 启动ES
```
# 先切换到ark用户(es不能用root启动)
su ark
# 到配置的Agent安装路径下的elasticsearch/es-5.6.9,执行 
./start.sh 
```
5. 启动grafana
```
# 到配置的Agent安装路径下的grafana-5.2.1,执行
./start.sh
```
### 15. agent起停
我们通过在录入机器端运行agent程序采集机器和MySQL实例信息，以及进行备份还原操作（录入后自动开启），每台机器上都会运行一个agent程序
```
# 查看screen的agent_screen是否存在
screen -ls 
# 如果存在agent_screen则进入
screen -r agent_screen
# 如果不存在则创建
screen -S agent_screen
# 启动agent进程
进入agent_deploy
./bin/arkagent -ip=配置库IP -port=配置库端口 -user=配置库用户名 -pass=配置库密码
# 退出screen session
Ctrl+A+D
```


### 16. MySQL实例信息提示无权限访问
MySQL实例信息是主机录入时部署的agent采集，agent使用的用户名为部署服务时设置的远程账号，并且我们的web直接获取MySQL实例信息也是使用这个账号，因此需要在MySQL实例上对 127.0.0.1 和 web服务机器ip 两个ip授权。我们进行备份还原以及监控操作都是通过这个账号来完成，而且后期的权限管理，SQL审核等功能都会使用这个账号，所以此账号需要数据库的所有权限。
```
grant all privileges on *.* to '远程账号用户名'@'127.0.0.1' identified by '远程账号密码' with grant option;
grant all privileges on *.* to '远程账号用户名'@'web服务IP' identified by '远程账号密码' with grant option;
```
### 17. 主机录入时，提示yum安装 xxx 失败
在目的尝试手动执行 yum install xxx
如果成功，但是录入时报错，请联系客服；
如果失败，则根据自身情况，添加下centos的base yum源，
或者在自己部署的yum源里添加对应的安装包；

### 18. MySQL部署等提示内存,磁盘资源不足时
可以更换更高配置的机器
也可以直接修改arkmate.agent_common_config里的name的deploy相关配置项,注意数字不能加引号

### 19. MySQL部署时一直卡顿没有反应
登陆目的机器ps -ef | grep arkagent 查看是否agent进程还在运行,如果没有则按照上面方法启动,如果启动不成功,请联系客服

### 20. 录入Centos6时报错  安装perl-Digest-MD5出错(暂时解决方案,节后更新版本)
使用新的agent部署包

wget http://mirror.cloud-ark.com/public_package/release/agent_deploy.tar.gz

替换arkcontrol/download下的agent_deploy.tar.gz
重新录入即可

### 21. 实例状态显示为 无访问权限
需要对用户设置的 远程账号(配置库中arkmate.init_mate_conf的agent_uer) 授权,需要对127.0.0.1以及web服务ip两个ip授权

### 22. 产品部署时循环安装Yum依赖
大部分循环依赖是日志输出是：
- 开始安装Yum依赖...
- numactl安装成功
- libaio安装成功
- rysnc安装成功
- screen安装成功
-libaio-devel安装成功
- 开始安装Yum依赖...

这是因为机器配置的Yum源中执行 yum install -y perl-Digest-MD5* 报错后出现Bug，导致循环安装Yum依赖。
解决方法：
1. 查看部署目录(deploy_server同级目录)下的 deploy.yaml
2. 手动yum install deploy.yaml需要的依赖包，根据日志输出，则还需要安装 perl-Digest-MD5* 、perl-Time-HiRes 、perl-DBD-MySQL ，  方法是  yum install -y 依赖包名
3. 大部分原因是由于perl-Digest-MD5* 安装失败，可以 rpm -ivh --force {你指定的安装目录}/agent_deploy/package/centos7/rpm/perl-Digest-MD5-2.39-1.el6.rf.x86_64.rpm 进行安装。
4. 手动安装yum源之后，编辑deploy.yaml,删除yums模块，注意留下pt_version.  编辑后的deploy.yaml文件内容如下：

package_url: http://mirror.cloud-ark.com:80/public_package/release </br> 

dependency:</br> 
  
  pt_version: percona-toolkit-3.0.4 </br> 

5. 重新部署arkcontrol即可。

### 23. 录入主机安装依赖包冲突,例如percona-xtrabackup-24-2.4.9-1.el6.x86_64.rpm
1. 卸载已装版本： yum -y  remove  percona-xtrabackup  使用table键自动补齐，例如为 yum -y  remove  percona-xtrabackup-24.x86_64
2. 重新录入或手动安装 rpm -ivh --force %/agent_deploy/package/centos7/rpm/percona-xtrabackup-24-2.4.9-1.el6.x86_64.rpm

### 24. Arkcontrol 巡检没有数据
查看 arkmate.ark_inspection 中有没有数据
1. 如果没有
可能是因为新录入机器上MySQL实例没有对agent授权(使用配置库中arkmate.init_mate_conf中的agent_user授权  grant all privileges on *.* to 'agent_user的user'@'%' identified by 'agent_pass的密码' with grant option;)授权后一般要等到第二天才会有数据,巡检间隔为24h, 也可以修改arkmate.agent_common_config中name为inspection行的config列,其中interval为间隔秒数
2. 如果有数据
查看web服务里的Arkcontrol/acme-server/acme_server.log日志查看具体原因,很可能是sql_mode需要去掉only_full_group_by

### 25. 安装arkit插件出错ERROR 1126 (HY000): Can't open shared library '/usr/lib64/mysql/plugin/arkit.so,undefined symbol: _Z21my_aes_crypt_free_ctxP15MyEncryptionCTX)
arkit 是基于MySQL5.7.20编译生成,因此必须安装在MySQL5.7.20中,升级配置库为MySQL5.7.20即可:
1. 登陆配置库查看basedir后,关闭配置库
```
show variables like 'basedir'; #查看配置库basedir,例如 /data/ark/arkdb/multi/3306/private/
shutdown; # 关闭配置库
```

2. 安装ark-mysql57-5.7.20-1.el6.x86_64.rpm
```
cd Arkcontrol/package
tar -zxvf agent_deploy.tar.gz
rpm -ivh Arkcontrol/package/agent_deploy/package/centos7/rpm/ark-mysql57-5.7.20-1.el6.x86_64.rpm (如果报错冲突rpm -qa | grep ark 查看冲突包, rpm -e 包名, 卸载后重新安装即可)
```

3. 替换执行文件
```
cp -fr /opt/ark/arkdb/cellar/mysql57 basedir(例如/data/ark/arkdb/multi/3306/private/)
```
4. 启动mysql(根据实例端口调整路径)
```
nohup arkdb/3306/private/bin/mysqld_safe --defaults-file=arkdb/3306/etc/my.cnf &
```