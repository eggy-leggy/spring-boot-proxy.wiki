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
systemctl status proxy-oath2-java
```

## 启动应用，并设置开机启动
```
systemctl start proxy-oath2-java
systemctl enable proxy-oath2-java
```
