# Arkcontrol产品

### 支持的OS
- Centos6.X
- Centos7.X

### 重新部署时端口被占用的问题
在deploy-server目录下执行
```
 ./nginx-1.8.0/nginx_conf/sbin/nginx -p ./nginx-1.8.0/nginx_conf/ -s stop
```