# git配置
## git配置文件

~/.gitconfig
```ini
[user]
name = Lawwaikit
email = LUOWEIJIE1030@gmail.com
[http]
proxy = http://127.0.0.1:7892
[https]
proxy = http://127.0.0.1:7892
[init]
defaultBranch = main
[credential]
helper = store
```

## git凭据
经过实验，使用gh程序是最省心的
Linux下安装
~~~bash
sudo apt install gh
gh auth login
- 选择 `GitHub.com`
- 协议选 `HTTPS`
- 问是否用 GitHub 凭据认证 Git 时，输入 `Y`
- 认证方式选 `Login with a web browser`，复制终端里的一次性代码，在浏览器打开链接粘贴授权即可
~~~
# ssh
生成ssh key
```bash
ssh-keygen -t ed25519 -C "Gitee SSH Key"  # -C是注释,目前的管理方式：主机名_加密方式_用途，比如 LWJ-ASUS_ed25519_github

# 提示Enter file的时候指定 文件位置 和 文件名
Enter file in which to save the key (C:\Users\Lawwaikit/.ssh/id_ed25519):
```


