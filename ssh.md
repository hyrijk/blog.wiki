### 生成密钥对
```
ssh-keygen -t rsa -C "your_email@example.com"
```

### 公钥配置
```bash
# 粘贴公钥
cd
mkdir .ssh
vi .ssh/authorized_keys

# 修改权限
chmod 700 -R .ssh
chmod 600 .ssh/authorized_keys
```
#### 开启公钥登录
```
sudo vi /etc/ssh/sshd_config
```
将以下三行配置开启
```
RSAAuthentication yes
PubkeyAuthentication yes
AuthorizedKeysFile      .ssh/authorized_keys
```
重启 sshd 服务
```
sudo service sshd restart
```

### 相关文件权限
- .ssh 700
- .ssh/config 644
- .ssh/authorized_keys 600
- 