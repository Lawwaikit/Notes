前置：[[04-集成webhook或者轮询SCM]]

# Multibranch Pipeline 基础知识

## 什么是 Multibranch Pipeline？

### 为什么需要 Multibranch Pipeline？

先回顾你目前的项目结构。

假设你的 pytest 项目有三个分支：

|Git 分支|测试策略|
|---|---|
|main|完整测试集|
|develop|常规回归测试|
|feature/login|快速冒烟测试|

使用普通 Pipeline 时，你需要自己管理每个分支对应的 Job。

例如，创建三个 Pipeline Job，分别绑定三个 Git 分支。

这存在几个问题：

- 每增加一个 feature 分支，可能就需要创建一个新的 Jenkins Job。
- 每个 Job 都需要维护相应的 Git 配置。
- 分支删除后，还需要人工清理对应的 Job。
- 不同分支的构建记录分散在不同 Job 中。

Multibranch Pipeline 就是为了解决这些问题而设计的。

**Multibranch Pipeline 可以自动发现 Git 仓库中的多个分支，并为每个符合条件的分支创建对应的子 Job，自动读取该分支中的 Jenkinsfile 并执行流水线。**

### Multibranch Pipeline 的工作原理

## Multibranch Pipeline 架构

![](../../../zimages/Pasted%20image%2020261209173753.png)

这里需要理解三个关键角色：

**1. Multibranch Pipeline Job**

这是父级 Job，负责扫描 Git 仓库、发现分支和管理子 Job。

**2. Branch Job**

每个符合发现规则的 Git 分支都会对应一个子 Job，例如 `main`、`develop` 和 `feature%2Flogin`。这些子 Job 分别拥有独立的构建记录。

**3. Jenkinsfile**

Jenkins 会在每个分支中查找 Jenkinsfile，并使用对应分支中的 Jenkinsfile 执行流水线。

这意味着不同分支甚至可以拥有不同的 Jenkinsfile。

### 普通 Pipeline 与 Multibranch Pipeline 的区别

这是本阶段最重要的概念之一。

|对比维度|普通 Pipeline|Multibranch Pipeline|
|---|---|---|
|Job 数量|通常需要手动创建|自动发现并管理分支 Job|
|分支识别|通常需要手动配置|自动识别|
|Jenkinsfile|通常使用固定配置|每个分支独立读取|
|BRANCH_NAME|通常不可用|自动提供|
|分支删除|人工管理|扫描后可自动识别删除|
|PR 管理|需要额外配置|配合 Branch Source 插件支持|

举个例子。

普通 Pipeline 的逻辑是：

```text
pytest-pipeline
    └── 手动指定 main
```

Multibranch Pipeline 的逻辑是：

```text
pytest-multibranch
    ├── main
    ├── develop
    ├── feature/login
    └── feature/report
```

注意，Multibranch Pipeline 并不是简单地把多个 Pipeline 放在一个文件夹里，而是具有自动发现分支、创建分支 Job 和管理分支生命周期的能力。

### Multibranch Pipeline 需要什么插件？

创建 Multibranch Pipeline 需要相应的 Jenkins 插件支持。

| 插件                    | 作用                 | 是否需要            |
| --------------------- | ------------------ | --------------- |
| Pipeline: Multibranch | 提供多分支 Pipeline 功能  | 必须              |
| Branch API            | 提供分支发现和管理能力        | 通常作为依赖安装        |
| Git                   | 提供 Git SCM 支持      | 必须              |
| GitHub Branch Source  | 集成 GitHub，发现分支和 PR | 本课程 GitHub 场景需要 |

其中，GitHub Branch Source 是本阶段的重要插件。

它负责连接 GitHub 仓库，发现 Git 分支、Pull Request，并将它们交给 Jenkins 管理。

注意：GitHub 插件（GitHub Plugin）与 GitHub Branch Source 不是同一个插件。后者才是本课程配置 Multibranch Pipeline 的核心 GitHub 集成插件。

## 创建 Multibranch Pipeline Job

进入 Jenkins Dashboard，点击：

`New Item → 输入 Job 名称 → 选择 Multibranch Pipeline → OK`

建议 Job 名称：

```text
pytest-multibranch
```

创建完成后，进入 Job 配置页面。

你会看到 Multibranch Pipeline 特有的配置区域。

### 配置 Branch Sources

找到配置页面中的：

`Branch Sources → Add source → GitHub`

这里配置的是 Jenkins 如何连接 GitHub 并发现仓库中的分支。

主要配置如下：

|配置项|建议值|说明|
|---|---|---|
|Credentials|选择 GitHub 凭据|私有仓库需要认证，公开仓库可先尝试匿名访问|
|Repository HTTPS URL|你的 GitHub 仓库地址|例如 `https://github.com/username/pytest-project.git`|
|Repository Owner|你的 GitHub 用户名或组织名|根据插件界面要求填写|

注意，不同版本的 GitHub Branch Source 插件界面可能略有差异。如果界面直接要求 Repository URL，就填写完整仓库地址；如果使用 Owner 和 Repository 两个字段，则分别填写。

#### GitHub 凭据如何配置？

如果你的仓库是 Public，可以先使用匿名访问，降低配置复杂度。

如果是 Private，建议创建 GitHub Personal Access Token。

GitHub 操作路径：

`GitHub → Settings → Developer settings → Personal access tokens`

对于仅用于读取私有仓库的学习场景，优先考虑 Fine-grained token，并授予目标仓库的 Contents: Read-only 权限。

然后回到 Jenkins：

`Manage Jenkins → Credentials → System → Global credentials → Add Credentials`

填写：

|配置项|值|
|---|---|
|Kind|Username with password|
|Username|GitHub 用户名|
|Password|GitHub Token|
|ID|github-read-token|

这里使用 Username with password，是为了满足 Git HTTPS 凭据的常见配置方式。不要将 Token 直接写进 Jenkinsfile 或仓库。

### 配置分支发现策略

找到：

`Branch Sources → Behaviors`

这里决定 Jenkins 应该发现哪些 Git 分支。

对于当前学习阶段，先使用最简单的配置。

选择：

**Discover branches**

通常可以看到类似的策略选项：

|策略|含义|
|---|---|
|Exclude branches that are also filed as PRs|如果分支已经作为 PR 被发现，则不再重复作为普通分支构建|
|Only branches that are also filed as PRs|只发现已经关联 PR 的分支|
|All branches|发现所有符合条件的分支|

当前选择：**All branches**

这样 Jenkins 就能够发现 main、develop、feature/login 等普通分支。

暂时不配置 Pull Request 发现策略，我们将在后续课程专门学习。

### 配置 Jenkinsfile 路径

继续找到：

`Build Configuration`

选择：

**by Jenkinsfile**

这里需要配置 Script Path。

默认值通常是：

```text
Jenkinsfile
```

它表示 Jenkins 会在每个被发现的分支根目录中寻找 Jenkinsfile。

例如：

```text
pytest-project/
├── Jenkinsfile
├── requirements.txt
├── pytest.ini
├── tests/
└── utils/
```

需要特别注意：

**Multibranch Pipeline 会读取各个分支自己的 Jenkinsfile，而不是统一使用 main 分支的 Jenkinsfile。**

假设：

main 分支有一个 Jenkinsfile，develop 分支也有一个 Jenkinsfile，那么 Jenkins 会分别读取它们。

这也是多分支流水线能够实现不同分支执行不同策略的重要基础。

### 保存并执行首次分支扫描

完成配置后，点击 Save。

进入刚创建的 `pytest-multibranch` Job。

找到：

`Scan Multibranch Pipeline Now`

点击执行。

这个操作会触发一次 Branch Indexing，也就是分支索引扫描。

Jenkins 会执行以下工作：

1. 连接 GitHub 仓库。
2. 获取远程分支信息。
3. 根据 Branch Discovery 策略筛选分支。
4. 检查各分支是否存在 Jenkinsfile。
5. 为符合条件的分支创建对应的子 Job。
6. 根据各分支的 Jenkinsfile 创建构建任务。

如果一切正常，你应该能看到类似的结构：

![[Pasted image 20261209173850.png]]

## Multibranch Pipeline 如何自动发现新分支？

这里有一个重要机制：Branch Indexing。

它不仅在第一次创建 Job 时执行，还可以周期性执行，或者通过 SCM 事件触发。

例如：

你在本地创建新分支：

```bash
git switch -c feature/login
```

推送到 GitHub：

```bash
git push -u origin feature/login
```

之后 Jenkins 通过分支扫描发现这个新分支，就可以自动创建对应的 Branch Job。

但是需要区分两个事件：

|事件|作用|
|---|---|
|Branch Indexing|发现新分支、检查 Jenkinsfile、更新分支 Job|
|Branch Build|执行某个分支的 Jenkinsfile|

扫描并不等于一定执行测试。是否触发构建，还取决于分支是否需要构建、SCM 事件及相关配置。

### 如何自动执行分支扫描？

在 Multibranch Pipeline 配置页面找到：

`Scan Multibranch Pipeline Triggers`

可以启用：

**Periodically if not otherwise run**

例如设置为每天扫描一次。

这相当于为分支发现机制提供定期兜底。

不过，你已经成功打通 GitHub Webhook，后续我们可以进一步配置 GitHub Branch Source 的事件触发，让仓库事件能够通知 Jenkins 更新分支索引。

# 分支发现策略、PR 发现策略与分支过滤

上一节已经完成 Multibranch Pipeline 的基本创建。本节进一步学习 GitHub Branch Source 的核心配置，解决三个问题：Jenkins 应该发现哪些分支？应该如何发现 Pull Request？如何避免不需要的分支触发构建？

这三个问题直接决定了多分支 CI 的管理范围。

## 普通分支发现策略（Discover Branches）

首先明确：GitHub Branch Source 不会无条件地把仓库中所有内容都创建为 Jenkins Job，而是根据 Branch Discovery 策略决定发现哪些分支。

进入：

`pytest-multibranch → Configure → Branch Sources → Behaviors → Add`

选择 `Discover branches`。

通常可以看到以下策略：

|策略|含义|
|---|---|
|Exclude branches that are also filed as PRs|如果某个分支已经作为 PR 被发现，则不再作为普通分支重复构建|
|Only branches that are also filed as PRs|只发现已经关联 PR 的分支|
|All branches|发现所有符合条件的普通分支|

举例，假设 GitHub 仓库存在以下分支：

```text
main
develop
feature/login
feature/report
bugfix/api
```

如果选择 `All branches`，Jenkins 会尝试发现所有这些分支。

如果选择 `Exclude branches that are also filed as PRs`，那么已经作为 PR 被发现的分支可以避免重复创建普通分支构建任务。

**工程建议：** 目前你的项目先使用 `All branches`，因为我们还没有完成 PR 发现配置，先保证普通分支可以正常工作。

## Pull Request 发现策略（Discover Pull Requests）

这是本节最重要的内容。

### 什么是 Pull Request？

Pull Request（PR）是 GitHub 提供的一种代码合并请求机制。

例如，开发者在 `feature/login` 分支完成登录接口自动化测试后，希望将代码合并到 `develop`。

典型流程：

![[Pasted image 20261209174006.png]]

PR 的价值在于：代码正式合并之前，就可以执行自动化质量检查。

### Jenkins 如何发现 PR？

在 GitHub Branch Source 的 Behaviors 中添加：

`Discover pull requests from origin`

这里的 origin 指当前 GitHub 仓库本身，而不是 Fork 仓库。

通常有三种策略：

|策略|含义|
|---|---|
|Merging the pull request with the current target branch revision|测试 PR 代码与目标分支最新代码合并后的结果|
|The current pull request revision|只测试 PR 当前提交的代码|
|Both the current pull request revision and the merge revision|两种方式都测试|

这三种策略非常重要。

假设：

- develop 当前有 Commit A。
- feature/login 有 Commit B。
- feature/login 准备合并到 develop。

**策略一：Merging**

Jenkins 测试的是模拟将 feature/login 合并到 develop 后的代码。

这样可以提前发现两个分支之间的集成问题。

**策略二：Current pull request revision**

Jenkins 只测试 PR 当前的源分支代码，不主动将目标分支最新代码合并进来。

**策略三：Both**

两种版本都进行测试，覆盖更全面，但构建成本也更高。

对于你的 pytest 项目，我建议初期选择：

`Merging the pull request with the current target branch revision`

因为它更贴近实际合并后的代码状态。

需要注意，PR 构建测试的是 Jenkins 根据 PR 当前状态获取的代码快照，不代表 PR 在整个审核期间都始终与目标分支保持最新。

## 分支发现和 PR 发现有什么区别？

这两个功能容易混淆。

假设 GitHub 仓库存在：

- `main`
- `develop`
- `feature/login`

现在开发者创建一个 PR：

`feature/login → develop`

如果只启用普通分支发现，Jenkins 只会发现 Git 分支，不会因此自动创建专门的 PR 构建任务。

如果启用 PR 发现，Jenkins 还会发现这个 Pull Request，并创建对应的 PR Job。

## Fork Pull Request 发现策略

除了仓库内部的 PR，GitHub 还支持 Fork PR。

例如，外部开发者 Fork 你的仓库，在自己的仓库修改代码，然后向你的原始仓库提交 PR。

这时 GitHub Branch Source 还需要决定是否发现来自 Fork 的 PR。

在 Behaviors 中添加：

`Discover pull requests from forks`

通常也有三种构建策略，与 Origin PR 类似。

|策略|含义|
|---|---|
|Merging|测试 PR 与目标分支合并后的结果|
|The current pull request revision|只测试 PR 当前代码|
|Both|两种版本都测试|

另外，Fork PR 还有一个安全问题：外部贡献者可能修改 Jenkinsfile，甚至在流水线中执行任意 Shell 命令。

因此，**不要轻易向不可信 Fork PR 提供 GitHub Token、部署凭据或其他敏感环境变量。**

对于目前的个人学习项目，可以暂时不启用 Fork PR 发现，只学习同一个仓库内部的 PR 即可。

## 分支过滤规则（Filter by name）

假设你的 GitHub 仓库未来存在以下分支：

```text
main
develop
feature/login
feature/report
feature/payment
bugfix/api
release/v1.0
test/experiment
```

但你希望 Jenkins 只管理：

```text
main
develop
feature/*
```

这时就需要分支过滤。

在 GitHub Branch Source 的 Behaviors 中，可以添加：

`Filter by name (with wildcards)`

不同插件版本可能显示为相近的名称，核心作用都是通过包含和排除规则筛选分支。

例如：

![[Pasted image 20261209174116.png]]

这里需要注意，过滤规则针对的是分支发现，不是测试用例过滤。

例如，排除 `bugfix/api` 意味着 Jenkins 不会为这个普通分支创建对应的分支任务，并不是创建了 Job 但跳过 pytest。

对于你的项目，初期建议先不设置复杂的过滤规则，等 main、develop、feature 分支都验证成功后，再添加过滤。

## 分支与 PR 的 Jenkins Job

**![[Pasted image 20261209174131.png]]

因此，实际项目中需要同时考虑普通分支发现和 PR 发现策略。

如果两者配置不合理，就可能出现同一个代码变更触发多个构建的情况。

## GitHub Webhook 如何配合 Multibranch Pipeline？

你之前已经成功配置 GitHub Webhook，因此这里重点讲它在 Multibranch Pipeline 中承担的角色。

普通 Pipeline 的 Webhook 主要用于通知 Jenkins 某个仓库发生了代码变化。

而 Multibranch Pipeline 还需要解决一个额外问题：**仓库发生变化后，Jenkins 是否需要重新扫描分支和 PR？**

这里涉及两个不同的操作：

|操作|作用|
|---|---|
|Webhook 事件通知|告诉 Jenkins GitHub 发生了 Push、PR 等事件|
|Branch Indexing|重新检查仓库，发现新分支、PR 或分支状态变化|

例如：

**场景 A：已有 feature 分支发生 Push。**

GitHub 发送 Push Webhook → Jenkins 接收事件 → 对应分支可能触发构建。

**场景 B：开发者新建 feature/payment 分支。**

GitHub 发送 Push Webhook → Jenkins 更新分支索引 → 发现新分支 → 创建对应 Branch Job。

**场景 C：开发者创建 PR。**

GitHub 发送 Pull Request Webhook → Jenkins 更新 PR 索引 → 发现 PR → 创建 PR Job。

需要注意，Webhook 事件处理和分支索引不是完全相同的机制。具体是否触发索引或直接触发分支构建，取决于事件类型、插件版本和当前索引状态。

### 推荐配置

对于你目前的学习环境：

- 保留已经验证成功的 GitHub Webhook。
- 使用 GitHub Branch Source 管理分支发现和 PR 发现。
- 保留 `Scan Multibranch Pipeline Triggers` 作为定期扫描的兜底机制。
- 暂时不需要再单独为每个 Branch Job 配置 Poll SCM。

尤其需要注意：不要认为之前普通 Pipeline 的 Webhook 配置一定能直接覆盖 Multibranch Pipeline 的所有事件。迁移后需要单独验证 Push 和 PR 两种事件。

# Multibranch Pipeline 的分支删除、扫描与构建历史管理
	

上一节学习了 Jenkins 如何发现 Git 分支和 Pull Request。本节进一步学习 Multibranch Pipeline 的生命周期管理。

核心问题是：当 GitHub 中的分支发生变化时，Jenkins 如何同步？如果分支被删除，对应的 Jenkins Job 怎么处理？构建历史又应该如何管理？

## Branch Indexing：分支扫描机制

### 什么是 Branch Indexing？

Branch Indexing（分支索引）是 Multibranch Pipeline 的核心机制。

它负责定期或根据事件重新检查 Git 仓库，识别仓库当前有哪些分支和 PR，以及它们是否符合发现规则。

例如，GitHub 仓库发生以下变化：

|GitHub 变化|Jenkins 可能执行的操作|
|---|---|
|创建 feature/login|发现新分支，创建 Branch Job|
|feature/login 提交新代码|更新对应分支信息，触发构建|
|创建 Pull Request|发现 PR，创建 PR Job|
|删除 feature/login|将对应 Branch Job 标记为孤立任务|
|修改 Jenkinsfile|重新识别 Jenkinsfile，可能触发构建|

这里有一个重要区别：

**Branch Indexing 负责同步分支结构，Pipeline Build 负责执行实际流水线。**

两者不能混为一谈。

### 如何手动执行 Branch Indexing？

进入：`Jenkins → pytest-multibranch`
点击：`Scan Multibranch Pipeline Now`
执行后，进入：`pytest-multibranch → Scan Multibranch Pipeline Log`

你可能看到类似的日志：

```text
Checking branch main
Met criteria
Jenkinsfile found
Created branch project

Checking branch develop
Met criteria
Jenkinsfile found
Created branch project

Checking branch feature/login
Met criteria
Jenkinsfile found
Created branch project
```

具体日志会受到插件版本和配置影响。

建议重点关注以下信息：

- 是否成功连接 GitHub。
- 是否发现目标分支。
- 是否找到 Jenkinsfile。
- 是否创建或更新 Branch Job。
- 是否存在权限错误或 SCM 访问失败。

如果某个分支没有创建 Job，不一定是 Jenkins 故障，也可能是分支过滤规则不匹配，或者该分支没有 Jenkinsfile。

## 分支删除后，Jenkins 如何处理？

假设你在 GitHub 删除了：

```text
feature/login
```

那么 Jenkins 下一次扫描仓库时，会发现这个分支已经不存在。

但是 Jenkins 不一定会立即删除对应的 Branch Job。

这里涉及一个重要配置：

**Orphaned Item Strategy（孤立任务处理策略）。**

### 什么是 Orphaned Item？

Orphaned Item 指的是已经不再符合当前分支发现条件，但 Jenkins 中仍然保留着的子 Job。

例如：

![[Pasted image 20261209174401.png]]

如果 Jenkins 发现分支删除后，立即删除对应 Job，那么该 Job 的构建历史也会受到影响。

因此 Jenkins 提供了孤立任务保留策略。

### 配置 Orphaned Item Strategy

进入：

`pytest-multibranch → Configure`

找到：

`Orphaned Item Strategy`

不同版本的界面可能略有差异，通常可以配置：

|配置项|含义|
|---|---|
|Days to keep old items|孤立任务保留多少天|
|Max # of old items to keep|最多保留多少个孤立任务|

例如：

```text
Days to keep old items: 7
Max # of old items to keep: 5
```

含义是：孤立任务最多保留 7 天，同时最多保留 5 个。

这里需要注意，具体删除行为会受插件实现及配置共同影响。设置保留策略不意味着分支删除后立即清理，也不意味着普通分支 Job 的构建历史会按这个策略清理。

### 我的推荐配置

你的 pytest 项目属于个人学习环境，可以先设置：

|配置项|建议值|
|---|---|
|Days to keep old items|7|
|Max # of old items to keep|5|

这样可以保留短期历史，避免删除分支后残留大量无用任务。

## 构建历史管理

除了孤立任务，另一个需要关注的是每个 Branch Job 的构建历史。

例如，feature/login 每次 Push 都触发一次测试。

如果每天产生 20 次构建，一个月就可能积累数百条构建记录。

因此需要配置构建历史保留策略。

### Build Discarder

Jenkins 提供了 Build Discarder，用于清理过期构建记录及对应的构建产物。

在 Declarative Pipeline 中可以这样配置：

```groovy
pipeline {
    options {
        buildDiscarder(
            logRotator(
                numToKeepStr: '20',
                daysToKeepStr: '30',
                artifactNumToKeepStr: '10',
                artifactDaysToKeepStr: '15'
            )
        )
    }

    agent any

    stages {
        stage('Test') {
            steps {
                sh 'pytest'
            }
        }
    }
}
```

参数含义：

|参数|含义|
|---|---|
|numToKeepStr|最多保留 20 次构建|
|daysToKeepStr|最多保留 30 天的构建|
|artifactNumToKeepStr|最多保留 10 次构建的归档产物|
|artifactDaysToKeepStr|归档产物最多保留 15 天|

注意：构建记录保留和归档产物保留是两个不同维度。

对于你的项目，Allure 报告也需要考虑归档策略。`buildDiscarder` 可以控制 Jenkins 构建记录和相关归档产物的保留，但 Allure 插件自己的报告存储和清理行为还需要结合插件配置检查。

### Multibranch Pipeline 中如何应用？

这里有一个值得注意的机制：

**每个分支执行的是自己分支中的 Jenkinsfile。**

因此，如果 main、develop、feature 分支使用相同的 Jenkinsfile，那么它们会应用相同的构建保留策略。

后续我们会学习如何根据分支使用不同的 Pipeline 逻辑，也可以让不同分支采用不同的保留策略。

## 扫描频率与构建频率

这两个概念必须分清楚。

|配置|控制对象|是否直接执行 pytest|
|---|---|---|
|Periodic Branch Scanning|仓库扫描|不一定|
|Webhook|GitHub 事件通知|视事件和插件处理而定|
|Poll SCM|SCM 变更检查|发现变更后触发|
|Build Now|手动构建|是|

例如，你设置：

```text
Periodic Branch Scanning: 每天一次
```

并不意味着 Jenkins 每天只执行一次测试。

如果 Webhook 已经正常工作，代码 Push 仍然可以触发相应构建。

周期扫描主要用于兜底，确保即使某些事件没有被及时处理，Jenkins 仍然能够通过后续扫描发现仓库状态变化。

对于你的环境，我建议：

- 保留 GitHub Webhook。
- 定期扫描设置为每天一次。
- 不要同时为每个 Branch Job 配置重复的 Poll SCM。
- 使用 Build Discarder 控制构建历史。

## 工程实践：验证分支生命周期

建议你实际完成一次分支创建和删除实验。

### 实验一：创建分支

本地执行：

```bash
git switch develop

git switch -c feature/lifecycle-test

git push -u origin feature/lifecycle-test
```

然后进入 Jenkins，执行：

`pytest-multibranch → Scan Multibranch Pipeline Now`

检查是否创建：

```text
feature-lifecycle-test
```

具体 Job 展示名称以 Jenkins 实际处理结果为准。

### 实验二：删除分支

本地执行：

```bash
git push origin --delete feature/lifecycle-test
```

然后再次执行 Branch Indexing。

观察 Jenkins 是否将对应 Job 标记为孤立任务，以及是否按照 Orphaned Item Strategy 进行保留。

### 实验三：验证构建历史

在 Jenkinsfile 中添加 Build Discarder 配置，连续触发几次构建，检查构建历史管理是否正常。

# 主分支、开发分支与功能分支的差异化 CI 策略

前面我们已经学习了 Multibranch Pipeline 如何自动发现分支、管理 PR，以及处理分支生命周期。本节开始解决一个实际问题：**不同分支应该执行不同的测试任务，而不是每次提交都运行完整测试集。**

对于你的 pytest 自动化测试项目，可以采用以下策略：

|分支类型|CI 策略|测试范围|
|---|---|---|
|`main`|完整测试|全量测试|
|`develop`|回归测试|常规回归集|
|`feature/*`|快速测试|Smoke 冒烟测试|
|Pull Request|合并前检查|代码检查与冒烟测试|

## Multibranch Pipeline 如何识别当前分支

Multibranch Pipeline 会为不同分支创建独立的 Branch Job。Jenkins 在执行 Pipeline 时，会自动提供一些环境变量，供 Jenkinsfile 判断当前构建属于哪个分支。

最重要的是以下几个变量：

|环境变量|含义|示例|
|---|---|---|
|`BRANCH_NAME`|当前分支或 PR Job 的名称|`main`、`develop`、`feature/login`、`PR-12`|
|`CHANGE_ID`|Pull Request 编号|`12`|
|`CHANGE_TARGET`|PR 目标分支|`main`|
|`CHANGE_BRANCH`|PR 源分支|`feature/login`|
|`BRANCH_IS_PRIMARY`|当前是否为仓库主分支|`true` 或 `false`|

注意：`BRANCH_NAME` 在 PR 构建中可能是 `PR-12`，而不是 PR 的源分支名称。因此，不能简单地通过 `BRANCH_NAME.startsWith('feature/')` 判断所有功能分支相关构建。

另外，这些变量主要由 Multibranch Pipeline 提供。你之前使用的普通 Pipeline Job 不一定存在这些变量。

## 使用 when 实现分支条件判断

Declarative Pipeline 提供了 `when` 指令，可以决定某个 Stage 是否执行。

**1. 判断指定分支**

```groovy
stage('Main Full Test') {
    when {
        branch 'main'
    }
    steps {
        sh 'pytest'
    }
}
```

只有 `main` 分支构建时才执行这个 Stage。

**2. 判断功能分支**

```groovy
stage('Feature Smoke Test') {
    when {
        expression {
            return env.BRANCH_NAME?.startsWith('feature/')
        }
    }
    steps {
        sh 'pytest -m smoke'
    }
}
```

这里使用 Groovy 的 `startsWith()` 判断分支名称是否以 `feature/` 开头。

**3. 判断 Pull Request**

```groovy
stage('PR Validation') {
    when {
        changeRequest()
    }
    steps {
        sh 'pytest -m smoke'
    }
}
```

`changeRequest()` 用于判断当前构建是否为 PR 构建。

如果需要判断 PR 的目标分支，可以进一步使用：

```groovy
when {
    changeRequest target: 'main'
}
```

这表示只有目标分支为 `main` 的 PR 才执行该 Stage。

## 为 pytest 项目设计差异化测试

现在把 Jenkins 分支判断与 pytest 测试策略结合起来。

首先，需要明确 pytest 如何识别冒烟测试。可以在测试函数上添加 marker：

```python
import pytest

@pytest.mark.smoke
def test_login_success():
    assert True

@pytest.mark.smoke
def test_login_failure():
    assert True

def test_user_detail():
    assert True
```

然后在 `pytest.ini` 注册 marker：

```ini
[pytest]
markers =
    smoke: 冒烟测试
    regression: 回归测试
    slow: 耗时较长的测试
```

这样就可以通过以下命令选择测试范围：

|命令|作用|
|---|---|
|`pytest`|执行全部测试|
|`pytest -m smoke`|只执行冒烟测试|
|`pytest -m regression`|只执行回归测试|
|`pytest -m "not slow"`|排除慢速测试|

注意：这些 marker 需要根据你现有项目的测试用例实际分类，不能仅仅注册 marker 就认为测试用例已经完成分类。

# Pull Request CI 实战与 GitHub 质量门禁

上一节已经实现了不同分支执行不同测试集。本节进一步学习 Pull Request（PR）与 Jenkins 的集成。

PR CI 的核心价值是：**开发人员提交合并请求后，Jenkins 自动执行测试，并将测试结果反馈给 GitHub，帮助团队判断代码是否具备合并条件。**

## 理解 PR CI 的完整流程

假设你有以下分支：

- `main`：主分支。
- `develop`：开发分支。
- `feature/login`：登录功能开发分支。

开发人员完成登录功能后，向 GitHub 提交 PR，请求将 `feature/login` 合并到 `develop`。

整个过程是：

1. **开发人员 Push 代码**，将 feature 分支推送到 GitHub。
2. **创建 Pull Request**，请求合并到 develop。
3. **GitHub 通知 Jenkins**，触发 Multibranch Pipeline 的 PR 发现或构建。
4. **Jenkins Checkout PR 代码**，执行代码检查和 pytest。
5. **Jenkins 发布测试结果**，将构建状态反馈给 GitHub。
6. **GitHub 根据检查结果控制合并**，满足质量门禁后允许合并。

这里有一个重要区别：PR 构建不一定直接测试源分支的原始代码。它取决于 GitHub Branch Source 的 PR 发现策略。

## PR 的两种构建策略

之前配置 GitHub Branch Source 时，我们讲过 `Discover pull requests from origin`。

这里详细理解两种策略。

**1. Merging the pull request with the current target branch revision**

Jenkins 测试的是 PR 源分支与目标分支当前版本合并后的结果。

例如，`feature/login` 要合并到 `develop`，Jenkins 会构造一个合并结果，再对这个结果执行测试。

这种策略更接近真正合并后的代码状态，可以提前发现源分支与目标分支之间的集成问题。

**2. The current pull request revision**

Jenkins 只测试 PR 当前源分支的代码，不主动将目标分支合并进来。

这种策略适合检查功能分支本身，但不能完整验证与目标分支合并后的结果。

**建议：** 你的项目优先使用 Merging 策略，因为我们希望在代码合并之前发现集成问题。

## 配置 GitHub Branch Source 的 PR 发现

进入 Multibranch Pipeline → Configure → Branch Sources → GitHub。

检查以下配置：

|配置项|建议|
|---|---|
|Discover branches|All branches|
|Discover pull requests from origin|Merging the pull request with the current target branch revision|
|Discover pull requests from forks|暂时不启用|
|Script Path|Jenkinsfile|

如果你已经配置过这些选项，不需要重复修改。

另外，PR 构建涉及 Jenkinsfile 的执行，因此不要轻易给外部 Fork PR 提供包含密码、Token 等敏感信息的凭据。

坑：Jenkins发现PR的Job名称一般是PR-5，这样的格式，分支扫描的时候不要配置 `Filter by name (with wildcards)` 即通配符过滤，否则会发现不到PR，除非配置通配 PR*

## PR 构建的 Jenkinsfile 配置

上一节已经介绍了 `changeRequest()`，现在我们把它应用到实际流水线。

下面是一个独立的 PR 检查 Stage：

```groovy
stage('PR Quality Gate') {
    when {
        changeRequest()
    }
    steps {
        echo "PR ID: ${env.CHANGE_ID}"
        echo "Source: ${env.CHANGE_BRANCH}"
        echo "Target: ${env.CHANGE_TARGET}"

        sh '''
            . venv/bin/activate
            pytest -m smoke --alluredir=allure-results
        '''
    }
}
```

如果希望只对合并到 `develop` 的 PR 执行，可以这样写：

```groovy
stage('Develop PR Validation') {
    when {
        changeRequest target: 'develop'
    }
    steps {
        sh '''
            . venv/bin/activate
            pytest -m smoke --alluredir=allure-results
        '''
    }
}
```

注意，PR 构建使用的是 PR Job 的 Jenkinsfile。对于 Merging 策略，实际执行的 Jenkinsfile 通常来自合并后的代码，因此需要确保目标分支中的 Jenkinsfile 本身也包含相应逻辑。

## 让 GitHub 显示 Jenkins 构建状态

这是本节最重要的工程知识。

前面的 Jenkins 流水线即使执行成功，也不意味着 GitHub 一定能显示 Jenkins 的构建结果。

我们需要让 Jenkins 将构建状态发布到 GitHub。

常见实现方式有两种。

**方式一：GitHub Commit Status Notification**

Jenkins 使用 GitHub 插件提供的提交状态通知能力，将构建结果发布到对应 Commit。

常见状态包括：

| Jenkins 结果  | GitHub 状态                  |
| ----------- | -------------------------- |
| SUCCESS     | success                    |
| FAILURE     | failure                    |
| UNSTABLE    | failure 或其他非成功状态，具体取决于集成方式 |
| IN PROGRESS | pending                    |

如果你使用 GitHub Branch Source，通常可以结合 GitHub Checks 或 Commit Status 相关集成实现状态反馈。

**方式二：GitHub Checks API**

GitHub Checks 能提供比简单 Commit Status 更丰富的信息，例如检查名称、执行状态、详细结果和注释。

不过它涉及 GitHub App 权限及插件支持，配置复杂度更高。

对于你目前的个人项目，建议先理解 Commit Status 的工作原理，暂时不必立即实现复杂的 Checks API 集成。

## GitHub 合并质量门禁

GitHub 提供 Branch Protection Rules 或 Rulesets，可以要求 PR 满足指定条件后才能合并。

例如，针对 `develop` 分支设置：

- 必须通过 PR 检查。
- 必须通过指定的 Jenkins Status Check。
- 必须解决所有 Review Conversation。
- 可以要求至少一个 Review Approval。

其中最关键的是 **Require status checks to pass before merging**。

配置时需要先让 Jenkins 成功向 GitHub 发布一次状态，之后 GitHub 才能识别相应的检查名称。

如果 GitHub 无法看到 Jenkins 的状态，就不能真正形成自动化质量门禁。

# Jenkins CI 工程化实践

## Jenkins 构建状态反馈 GitHub（Commit Status）

目前你的 Jenkins 已经实现了 Push 自动构建、Multibranch Pipeline 分支发现、PR 自动发现以及 PR 更新后自动构建。

但还有一个问题：**Jenkins 知道测试是否成功，GitHub 是否知道？**

**⚠️注意：只需要安装了GitHub插件就可以跳过以下内容，插件会自动反馈**

例如，开发人员创建 PR，希望将 `multi/develop` 合并到 `multi/main`。Jenkins 执行 pytest 后，即使测试失败，GitHub 的 PR 页面也未必能直接显示 Jenkins 的失败状态。

Commit Status 就是解决这个问题的机制。

### 理解 Commit Status

GitHub Commit Status 是 GitHub 提供的一种提交状态机制。第三方 CI 系统可以向 GitHub 的某个 Commit 发布状态。

常见状态如下：

|状态|含义|
|---|---|
|`pending`|构建正在执行|
|`success`|构建成功|
|`failure`|构建失败|
|`error`|构建发生错误|

例如，Jenkins 对 PR 对应的 Commit 执行测试，结束后向 GitHub 提交状态。

![[Pasted image 20261209175048.png]]

这里要区分两个概念：

- **Commit Status**：将 CI 结果关联到某个 Git Commit。
- **Branch Protection**：GitHub 根据 Commit Status 决定是否允许 PR 合并。

本节先实现前者，下一节再配置后者。

### Jenkins 如何发布 Commit Status

对于你的 Jenkins 环境，可以优先考虑 GitHub Branch Source 插件提供的集成能力。

需要注意，GitHub Branch Source 的 PR 发现、PR 构建和状态反馈是不同的功能。能够发现 PR，并不意味着 Jenkins 已经配置好状态发布。

常见实现路径有两种：

**方案 A：GitHub 插件的 Commit Status 通知**

使用 Jenkins GitHub 插件提供的 `GitHubCommitStatusSetter` 等能力，将构建结果发送给 GitHub。

**方案 B：GitHub Checks 集成**

使用 GitHub Checks API 发布检查结果，能够提供更丰富的检查详情，但通常需要 GitHub App 等认证配置。

对于当前个人项目，建议先使用方案 A，理解 Commit Status 的工作机制。

### 检查 Jenkins 插件和凭据

先检查是否安装了 **GitHub Plugin**。它与 GitHub Branch Source 是不同的插件，前者提供 Commit Status 发布能力，后者负责 Multibranch Pipeline 的分支和 PR 发现。

Jenkins plugin+1

进入 `Manage Jenkins → Plugins → Installed plugins`，搜索 GitHub。

如果已安装，不需要重复安装。接下来检查全局 GitHub Server 配置。

进入 `Manage Jenkins → Configure System → GitHub`，在 GitHub Servers 中添加或检查 GitHub Server：

|配置项|值|
|---|---|
|Name|GitHub|
|API URL|`https://api.github.com`|
|Credentials|用于发布状态的 GitHub Token|

这里有一个容易忽略的地方：你之前在 GitHub Branch Source 中配置的 Scan Credentials，不应直接假设会自动成为 GitHub Plugin 发布状态时使用的凭据。建议在全局 GitHub Server 配置中明确选择 Token 凭据。

如果使用 Fine-grained PAT，需要给目标仓库增加：

`Commit statuses: Read and write`

保留之前用于扫描仓库的读取权限即可，不需要开放全部仓库权限。

### 在 Jenkinsfile 中发布 Commit Status

GitHub Plugin 提供的 Pipeline Step 是：

```groovy
step([$class: 'GitHubCommitStatusSetter', ...])
```

官方文档将它称为通用的 GitHub Commit Status 设置步骤。

Jenkins+1

我们先实现一个简单版本：在流水线结束后，根据最终构建结果发布状态。

在现有 Jenkinsfile 的 `post` 部分添加：

```groovy
post {
    always {
        script {
            def result = currentBuild.currentResult ?: 'SUCCESS'

            def status = result == 'SUCCESS'
                ? 'SUCCESS'
                : 'FAILURE'

            def sha = sh(
                script: 'git rev-parse HEAD',
                returnStdout: true
            ).trim()

            step([
                $class: 'GitHubCommitStatusSetter',

                reposSource: [
                    $class: 'ManuallyEnteredRepositorySource',
                    url: 'https://github.com/Lawwaikit/pytest_jenkins_learn'
                ],

                commitShaSource: [
                    $class: 'ManuallyEnteredShaSource',
                    sha: sha
                ],

                contextSource: [
                    $class: 'ManuallyEnteredCommitContextSource',
                    context: 'ci/jenkins'
                ],

                statusBackrefSource: [
                    $class: 'BuildRefBackrefSource'
                ],

                errorHandlers: [
                    [$class: 'ShallowAnyErrorHandler']
                ],

                statusResultSource: [
                    $class: 'ConditionalStatusResultSource',
                    results: [
                        [
                            $class: 'BetterThanOrEqualBuildResult',
                            result: 'SUCCESS',
                            state: 'SUCCESS',
                            message: "Jenkins build #${env.BUILD_NUMBER} succeeded"
                        ],
                        [
                            $class: 'AnyBuildResult',
                            state: 'FAILURE',
                            message: "Jenkins build #${env.BUILD_NUMBER} failed: ${result}"
                        ]
                    ]
                ]
            ])
        }
    }
}
```

这里有几个重要细节。

**第一，Commit SHA。** 使用 `git rev-parse HEAD` 获取当前实际 Checkout 的 Commit SHA。对于你使用的 PR Merging 策略，这通常是 Jenkins 检出的合并结果对应的 SHA，而不是简单地使用源分支最新 Commit。

**第二，Context。** `ci/jenkins` 是状态检查的名称。以后配置 GitHub Branch Protection 时，需要使用相同的名称。

**第三，构建结果映射。** SUCCESS 发布为 `SUCCESS`，其他结果发布为 `FAILURE`。这里为了简化学习，将 UNSTABLE 和 ABORTED 也归入失败状态。

**第四，状态链接。** `BuildRefBackrefSource` 会将 GitHub 状态链接回 Jenkins 当前构建页面。

以上写法基于 GitHub Plugin 官方 Pipeline Step 参数。

Jenkins+1

### 验证 Commit Status

建议先只在 PR Job 上验证，不要立即将所有 Branch Job 都接入。

在 PR #5 中提交一次新代码，触发 Jenkins 构建。

构建完成后，进入 GitHub：

`Pull requests → PR #5 → Checks`

或者打开 PR 对应 Commit 的状态详情。

预期可以看到：

![[Pasted image 20261209175231.png]]

如果测试失败，则应显示 Failure。

如果 GitHub 没有显示状态，优先检查 Jenkins Console Output 中的异常信息，尤其是 GitHub 认证、Commit SHA 和 API 权限。

## GitHub Branch Protection 与 PR 合并质量门禁

上一课已经验证，Jenkins 能够向 GitHub 发布两种状态：

- `continuous-integration/jenkins/branch`：普通分支构建状态。
- `continuous-integration/jenkins/pr-merge`：PR 合并结果构建状态。

本节要实现的是：**让 GitHub 强制要求 Jenkins 的 PR 检查通过，才允许代码合并到** `multi/main`**。**

### 理解 Branch Protection

GitHub 默认允许具有相应权限的开发人员合并 PR，即使 CI 检查失败，也可能允许合并。

Branch Protection 的作用就是为目标分支设置合并条件。

例如，我们希望实现：

![[Pasted image 20261209175247.png]]

如果 Jenkins 测试失败，GitHub 就会阻止合并。

### 配置 GitHub Branch Protection Rules

进入 GitHub 仓库：

`Settings → Branches → Branch protection rules → Add rule`

如果你的仓库使用新版 Rulesets，也可以通过 `Settings → Rules → Rulesets` 配置。本节先使用传统 Branch Protection Rules 讲解。

填写规则：

|配置项|值|
|---|---|
|Branch name pattern|`multi/main`|
|Require a pull request before merging|开启|
|Require status checks to pass before merging|开启|
|Require branches to be up to date before merging|暂时关闭|
|Require approvals|暂时关闭|

注意，Branch name pattern 填写的是目标分支名称 `multi/main`，而不是 `main`。

### 选择 Required Status Checks

开启 `Require status checks to pass before merging` 后，GitHub 会让你选择必需的检查项。

选择：

```text
continuous-integration/jenkins/pr-merge
```

不要优先选择：

```text
continuous-integration/jenkins/branch
```

原因是你当前使用的是 PR Merging 策略。我们希望 GitHub 检查的是 Jenkins 对 PR 合并结果的测试，而不只是源分支本身的测试。

另外，GitHub 通常需要先观察到某个 Commit Status，才能将其作为 Required Status Check。因此你现在已经成功发布过状态，应该能够看到对应选项。

保存规则。

### 验证质量门禁是否生效

我们需要做两次实验。

#### 实验一：测试成功时允许合并

确保 PR #5 的 `continuous-integration/jenkins/pr-merge` 显示成功。

重新打开 PR 页面，检查合并区域是否显示：

```text
All checks have passed
```

此时 GitHub 应该允许合并。

#### 实验二：测试失败时禁止合并

在 `multi/develop` 分支上，临时增加一个必然失败的测试：

```python
def test_jenkins_quality_gate():
    assert False, "Intentional failure for CI validation"
```

提交并 Push，等待 Jenkins 自动构建 PR。

预期结果：

**GitHub Pull Request**

**continuous-integration/jenkins/pr-merge**

Failure

**Merging is blocked**

Required status check has failed.

测试完成后，删除这个故意失败的测试，再次 Push，确认 Jenkins 恢复成功，GitHub 重新允许合并。

注意，GitHub 的管理员绕过权限、Ruleset 的 bypass 配置等可能影响最终限制效果。实验时应使用普通权限进行验证，或者确认管理员绕过选项没有启用。

### 几个需要理解的配置细节

**1. 为什么暂时关闭 Require branches to be up to date？**

开启后，GitHub 会要求 PR 分支包含目标分支最新的提交。如果目标分支更新，可能需要重新同步分支并重新运行 CI。

这属于更严格的集成质量控制，初期可以先关闭，等熟悉 PR 流程后再开启。

**2. 为什么只要求 PR Merge Check？**

因为你的 Jenkins 已经同时运行 Branch Job 和 PR Job。普通分支测试通过，不等于合并后的代码测试通过。PR Merge Check 更贴近实际合并结果。

**3. Branch Protection 与 Jenkins 有什么关系？**

Jenkins 负责执行测试并发布状态，GitHub 负责根据状态决定是否允许合并。两者职责分离，不需要 Jenkins 自己实现合并权限控制。
