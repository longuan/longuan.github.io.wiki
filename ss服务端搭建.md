搭建的整个过程总共就没几步

### 准备环境

首先安装python 和 pip

```bash
apt-get install python-pip python-m2crypto python-setuptools
```

然后pip安装shadowsocks

```bash
pip install shadowsocks
```

### 启动ss

先写配置文件

```bash
vim /etc/ss.json
```

写上如下内容

```json
{
    "server":"my_server_ip",      #这里改成你的vps的IP
    "server_port":8388,           #在vps开放的端口
    "local_address": "127.0.0.1", 
    "local_port":1080,            #在你本机开放的端口
    "password":"mypassword",      #设置密码
    "timeout":300,               
    "method":"aes-256-cfb",       #加密方式
}
```


启动服务

```bash
ssserver -c /etc/ss.json -d start
```

### 多用户配置

上面只有1个端口和密码，要想实现多用户翻墙，只需修改配置文件

```json
{
    "server":"0.0.0.0",
    "port_password": {
        "端口1": "连接密码1",
        "端口2": "连接密码2"
    },
    "timeout":300,
    "method":"aes-256-cfb",
}
```

最后重启服务


https://medium.com/@unbiniliumm/%E5%A6%82%E4%BB%8A%E6%88%91%E8%BF%99%E6%A0%B7%E7%A7%91%E5%AD%A6%E4%B8%8A%E7%BD%91-95187ef07ced