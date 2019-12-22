# 开机自动加载规则
## 环境准备
### 1. 关闭firewalld

```
systemctl stop firewalld
systemctl disable firewalld
```

### 2. 安装iptables-services
```
yum install iptables-services -y
```

## 开始配置
### 1. 修改iptables配置文件【/etc/sysconfig/iptables】
```
# sample configuration for iptables service
# you can edit this manually or use system-config-firewall
# please do not ask us to add additional ports/services to this default configuration
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
-A INPUT -p icmp -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT
-A INPUT -j REJECT --reject-with icmp-host-prohibited
-A FORWARD -j REJECT --reject-with icmp-host-prohibited
-I INPUT -p tcp --dport 80 -j ACCEPT
-I INPUT -p tcp --dport 443 -j ACCEPT
-I INPUT -p tcp --dport 7080 -j ACCEPT
COMMIT
```

### 2. 开启iptables 并设置开机启动
```
systemctl start iptables
systemctl enable iptables
```

## 检查启动状态
```
iptables -L -n
```
是否包含以下内容
```
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         
ACCEPT     tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:7080
ACCEPT     tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:443
ACCEPT     tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:80
```