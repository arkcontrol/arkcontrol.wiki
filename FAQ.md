# Arkcontrol产品

### 支持的OS
- Centos6.X
- Centos7.X

### 关闭防火墙
ip:90无法访问时，尝试关闭防火墙。  
并在本机尝试telnet ip 90，查看服务是否正常

### 重新部署时端口被占用的问题
在deploy-server目录下执行
```
 ./nginx-1.8.0/nginx_conf/sbin/nginx -p ./nginx-1.8.0/nginx_conf/ -s stop
```
### 主机录入ssh账号权限问题
root或者其他免密sudo的账号都可以

### 主机录入时遇到创建路径失败的问题
修改下  /etc/sudoers 文件,注释掉 Defaults requiretty 这行即可

### init system properties failed
init system properties failed, exit status 255, source="es/step.go:41"
在download/monitor/conf/ini_sys_properties.sh 手动执行以下这个sh，查看shell的输出结果，一般会提示unkown key，有可能是因为之前写入了脏数据，将不正确的key注释掉即可。

### 安装mysql的rpm时依赖libaio.so.1,有的需要手动安装一下
yum install -y libaio.so.1