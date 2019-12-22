# 环境准备
## 检查Java环境
```
java -version
```
java安装
```
yum install java-1.8.0-openjdk -y
```

# 开始配置
## 创建shell脚本
```
/opt/java/bin/start.sh    # 启动
/opt/java/bin/stop.sh     # 停止
/opt/java/bin/restart.sh  # 重启
```

## 配置systemd文件
### 1. 在【/usr/lib/systemd/system】中创建proxy-oath2-java.service文件
```
[Unit]
Description=proxy oath2 java 
After=network.target

[Service]
Type=forking
ExecStart=/opt/java/bin/start.sh
ExecRestart=/opt/java/bin/restart.sh
ExecStop=/opt/java/bin/stop.sh

[Install]
WantedBy=multi-user.target
```

### 2.检查systemd命令
```
systemctl start proxy-oath2-java  # 启动服务
systemctl stop proxy-oath2-java   # 停止服务
systemctl status proxy-oath2-java # 查看服务状态
```

## 启动应用，并设置开机启动
```
systemctl start proxy-oath2-java   # 启动服务
systemctl enable proxy-oath2-java  # 设置开机自动启动
```

## 服务检查
### 1.检查是否有开机自启动【enabled】
### 2.开机后检查服务状态是否为【active (running)】
```
[root@host1]# systemctl status proxy-oath2-java
● proxy-oath2-java.service - proxy oath2 java
   Loaded: loaded (/usr/lib/systemd/system/proxy-oath2-java.service; enabled; vendor preset: disabled)
   Active: active (running) since Sun 2019-12-22 11:48:48 CST; 7h ago
  Process: 1012 ExecStart=/opt/java/bin/start.sh (code=exited, status=0/SUCCESS)
```
