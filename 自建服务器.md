# TailScale+RustDesk构建自己的服务器

> 本文主要以ubuntu为服务器，Mac作为客户端进行构建，Windows客户端同理

## 服务器端

### 1.服务器端安装TailScale

```shell
curl -fsSL https://tailscale.com/install.sh | sh #这里需要登陆tailscale账号
sudo tailscale up #启动tailscale
```

### 2.查看tailscale ip和status

```shell
tailscale ip
tailscale status
```

### 3.开放防火墙端口

```shell
sudo ufw allow 21115/tcp
sudo ufw allow 21116/tcp
sudo ufw allow 21116/udp
sudo ufw allow 21117/tcp
# 可选：Web Client
sudo ufw allow 21118/tcp
sudo ufw allow 21119/tcp
sudo ufw reload
```

### 4.<a href="https://rustdesk.com/zh-cn/">安装RustDesk Linux端</a>

> 开启允许IP直接访问(如果没有打开，是无法登陆的)

<img src="img/001.png"></img>

## 客户端

## 1.安装<a href="https://tailscale.com/RustDesk">TailScale客户端</a>

## 2.安装TailScale，登陆用户开启VPN

## 3.在客户端中能看到服务器IP，直接在RustDesk中连接

<img src="img/002.png"></img>