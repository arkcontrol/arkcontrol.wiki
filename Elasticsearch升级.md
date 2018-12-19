考虑到用户可能有自建的elasticsearch集群，目前Arkcontrol自带的版本为5.6.9. 用户若想升级到6.X，参考如下。

## ES升级：5.6.9 --> 6.X
### 1.准备ES集群
确认新集群已启动，并获取集群配置信息，主要是：ip，port。若ES开启了认证，还需要用户名和密码

### 2.确认Grafana服务
确认grafana服务启动，并获取配置信息：ip/port/username/passwd(同上)

### 3.执行初始化脚本
[下载](http://mirror.cloud-ark.com/public_package/arkcontrol/update_es/es_update_to_6.X.tar.gz)升级包
解压执行：
```
./init_monitor \
  -es_ip= \
  -es_httpport= \
  -es_user=选填 \
  -es_passwd=选填 \
  -grafana_ip= \
  -grafana_port= \
  -grafana_user=选填 \
  -grafana_passwd=选填
```
为了保险起见，可以先将grafana中的dashboard和datasource删除，避免更新时发生冲突。

*默认安装的grafana账号密码为: admin/admin*

**验证**

- 检测es中索引模板是否创建：
```
curl ip:port/_template/ark_monitor-machine?pretty
curl ip:port/_template/ark_monitor-mysql?pretty
```
- 检测索引是否创建,存在ark-monitor-mysql-* / ark-monitor-machine-* 即创建成功
```
curl ip:port/_cat/indices?v
```
- 检测grafana中datasource是否存在，两项：machine_monitor / mysql_monitor
- 检测grafana中dashboard是否创建成功：home面板中，查看mysqlinfo/hostinfo/galera是否创建成功

*note:因为es写入数据时，如果索引不存在时会自动创建索引，这有可能会导致索引先于模板创建，导致索引格式不正确，此时grafana图表会报错，显示数据格式不对。当出现es中有数据，但是grafana无法出图时，在确保索引模板创建成功的前提下，删除索引，再等待自动创建即可*

### 4.修改Arkcontrol配置库

登陆Arkcontrol配置库
```
use arkmate;
select * from agent_common_config where name = 'monitor'\G
```
然后将对应的config字段的es配置修改为指定的集群即可

修改后观察Grafana中图表是否正常展示

若有疑问，请提issue或在群里咨询

