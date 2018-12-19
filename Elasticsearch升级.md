考虑到用户可能有自建的elasticsearch集群，目前Arkcontrol自带的版本为5.6.9.ES6.X版本中由于做了一些更新，导致索引模板不兼容，这里提供了手动更新的方式。

## 手动升级ES-5.6.9 --> ES-6.X
### 1.准备ES集群
确认新集群已启动，并获取集群配置信息，主要是：ip，port。若ES开启了认证，还需要用户名和密码

### 2.Grafana服务
确认grafana服务启动，并获取配置信息：ip/port/username/passwd(同上)

### 3.执行初始化脚本
下载初始化脚本，执行脚本

为了保险起见，可以先将grafana中的dashboard和datasource删除，避免更新时发生冲突。
```
检测索引是否创建
curl ip:port/_cat/indices?v
```

### 4.修改Arkcontrol配置库
```
登陆Arkcontrol配置库
use arkmate;
select * from agent_common_config where name = 'monitor'\G
然后将对应的config字段的es配置修改为指定的集群即可。
```

