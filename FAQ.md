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