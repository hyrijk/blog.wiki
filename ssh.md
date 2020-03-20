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

### host alias
> https://medium.com/%E6%B5%A6%E5%B3%B6%E5%A4%AA%E9%83%8E%E7%9A%84%E6%B0%B4%E6%97%8F%E7%BC%B8/how-to-setup-ssh-config-%E4%BD%BF%E7%94%A8-ssh-%E8%A8%AD%E5%AE%9A%E6%AA%94-74ad46f99818
```
Host alias-name                      # 用來連線的 alias 名稱
HostName server.name                 # host domain 或 ip
Port port-number                     # host 的 SSH port
IdentitiesOnly yes                   # 使用指定的 key
IdentityFile ~/.ssh/private_ssh_file # 指定 pem 或 pub 的 key 路徑
User username-on-remote-machine      # (選填)登入 SSH 的 username，
                                     #  只連 git 的話，可以不必要
ForwardX11 yes                       # (選填) 啟用回傳 GUI 
```