CI（持续集成）的核心：代码提交后自动验证，而不是每次都手动进入 Jenkins 点击 Build Now。

可以有以下两种方式 轮询SCM，webhook
# 轮询SCM
打开流水线配置，如图开启轮询SCM选项
![[Pasted image 20261130183633.png]]
比如 `H/5 * * * *` 就是每5分钟轮询一次

流水线主页左侧可以看到轮询的日志
![[Pasted image 20261130183729.png]]

当提交新代码后，即可触发轮询
![[Pasted image 20261130183810.png]]

# webhook
**代码提交触发（Webhook）**，实现开发者向 GitHub 推送代码后，Jenkins 自动触发构建并执行测试。

## jenkins配置webhook url
假设你的 Jenkins 地址是：
```text
http://192.168.1.100:8080/
```
Webhook 地址就是：
```text
http://192.168.1.100:8080/github-webhook/
```
注意，Webhook URL **必须是 GitHub 服务器能够访问到的地址**。`localhost`、`127.0.0.1`、仅 WSL 内部可访问的 IP 都不能直接作为 GitHub 的回调地址。

jenkins的流水线，需要

## github配置webhook url

进入你的 GitHub 仓库，打开仓库的 Settings。左侧选择 `Webhooks` → `Add webhook`，填写以下配置。

| 配置项          | 值                                    |
| ------------ | ------------------------------------ |
| Payload URL  | `http://你的Jenkins地址/github-webhook/` |
| Content type | `application/json`                   |
| Secret       | 初学阶段可以暂时不设置，正式项目建议配置                 |
| Which events | Just the push event                  |
| Active       | 勾选                                   |
|              |                                      |
后续触发日志，可以到次页面查看`Recent Deliveies`

## 确认 Jenkins 的代码拉取配置

Webhook 负责通知 Jenkins，真正拉取代码仍由 Jenkins Pipeline 的 Checkout 阶段完成。因此，你还需要确认 Jenkins Job 中的仓库地址、分支和 Jenkinsfile 配置正确。

如果你的 Job 是 Pipeline 类型，并且配置为 `Pipeline script from SCM`，检查以下项目：

|配置项|建议|
|---|---|
|SCM|Git|
|Repository URL|你的 GitHub 仓库地址|
|Credentials|私有仓库需要配置 Git 凭证|
|Branch Specifier|`*/main` 或你的实际分支|
|Script Path|`Jenkinsfile`|

已验证完成
http://localhost:38080/job/pytest_demo/7/

