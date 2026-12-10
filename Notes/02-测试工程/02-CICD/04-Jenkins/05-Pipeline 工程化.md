## **第一课：Jenkinsfile 结构设计与拆分**

本节课的目标不是学习新的 Pipeline 指令，而是对你现有的 Jenkinsfile 进行工程化重构。

你目前已经实现了：

GitHub 代码提交 → Jenkins Checkout → pytest 测试 → Allure 报告生成 → Jenkins 展示报告 → Docker 镜像构建。

这条流水线已经具备基本功能。接下来需要解决的问题是：**当流水线越来越复杂时，如何避免 Jenkinsfile 变成一个难以维护的大型脚本。**

未拆分 Jenkinsfile随着需求增加，会逐渐出现几个问题。

**第一，职责混杂。** Jenkinsfile 同时负责代码拉取、依赖安装、测试执行、报告处理和 Docker 构建。

**第二，重复代码增加。** 如果以后有多个 Pipeline，它们可能都需要执行相同的 Docker 构建逻辑。

**第三，修改成本增加。** 例如 Docker 构建逻辑发生变化，你可能需要修改多个 Jenkinsfile。

**第四，可读性下降。** 当 Jenkinsfile 达到几百行时，很难快速理解整个流水线的执行过程。

所以，工程化拆分的核心目的不是减少代码行数，而是：

**让主 Jenkinsfile 负责描述流程，让独立模块负责实现具体逻辑。**

Pipeline 可以按照职责划分为三个层次。
![[Pasted image 20261202135115.png]]

这三个层次分别解决不同的问题：

|层次|主要职责|典型内容|
|---|---|---|
|Jenkinsfile|流程编排|Stage、when、post|
|Groovy 函数 / load|逻辑复用|测试执行、镜像构建|
|Shared Library|跨项目复用|通用构建、通知、部署|

## **三、哪些逻辑适合抽取成函数？**

先区分两种情况。

### **1. 适合使用普通 Groovy 函数的逻辑**

如果某段逻辑具有明确的职责，并且可能在多个地方重复使用，就可以考虑封装成函数。

例如：

```
def buildDockerImage() {
    sh 'docker build -t pytest-demo:latest .'
}
```

然后在 Pipeline 中调用：

```
stage('Docker Build') {
    steps {
        script {
            buildDockerImage()
        }
    }
}
```

这里涉及一个重要知识点：**Declarative Pipeline 的** `steps` **中不能直接随意定义 Groovy 函数调用逻辑。**

因此，普通 Groovy 函数通常需要放在 Jenkinsfile 的顶层，然后通过 `script` 调用。

再看一个稍微完整的例子：

```
def runTests() {
    sh 'pytest'
}

def buildDockerImage() {
    sh 'docker build -t pytest-demo:latest .'
}

pipeline {
    agent any

    stages {
        stage('Test') {
            steps {
                script {
                    runTests()
                }
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    buildDockerImage()
                }
            }
        }
    }
}
```

这里的两个函数分别负责测试执行和 Docker 镜像构建。

### **2. 普通函数的局限**

假设你的 Jenkinsfile 中有以下函数：

```
def checkoutCode() {
    git branch: 'main',
        url: 'https://github.com/xxx/pytest-demo.git'
}

def installDependencies() {
    sh 'pip install -r requirements.txt'
}

def runTests() {
    sh 'pytest'
}

def buildDockerImage() {
    sh 'docker build -t pytest-demo:latest .'
}
```

随着函数数量增加，Jenkinsfile 依然会越来越长。

这时候就需要考虑将函数移动到独立的 Groovy 文件中。

这就是下一节将深入学习的 `load`。

## **四、什么时候应该使用独立 Groovy 文件？**

这里先了解基本思路，不急着深入 `load` 的语法。

假设项目结构调整为：

```
pytest-project/
│
├── Jenkinsfile
│
├── jenkins/
│   ├── checkout.groovy
│   ├── test.groovy
│   ├── allure.groovy
│   └── docker.groovy
│
├── requirements.txt
├── pytest.ini
├── tests/
└── ...
```

各文件职责如下：

|文件|负责内容|
|---|---|
|Jenkinsfile|Pipeline 流程编排|
|checkout.groovy|Git Checkout|
|test.groovy|依赖安装、测试执行|
|allure.groovy|Allure 报告处理|
|docker.groovy|Docker 镜像构建|

这样做的好处是，每个文件只负责相对独立的一部分工作。

例如，未来你想将 Docker 镜像 Tag 从 `latest` 改成 Git Commit ID，只需要重点修改 Docker 模块，而不需要在整个 Jenkinsfile 中寻找相关逻辑。

不过，注意一个问题：`load` 并不意味着这些 Groovy 文件自动成为独立的运行环境。它们仍然运行在 Jenkins Pipeline 的执行上下文中，可以使用 Pipeline 提供的步骤，但需要理解脚本的返回值和作用域规则。

# **第二课：load 的实际应用和模块拆分**

## **一、为什么需要 load？**

假设你目前的项目结构是：

```
pytest_jenkins_learn/
│
├── Jenkinsfile
├── requirements.txt
├── pytest.ini
├── tests/
│
└── ...
```

目前 Jenkinsfile 同时负责两件事情：

1. 定义流水线的执行流程。
    
2. 实现 Checkout、测试执行、报告发布等具体逻辑。
    

我们希望改造成：

```
pytest_jenkins_learn/
│
├── Jenkinsfile
│
├── jenkins/
│   ├── workspace.groovy
│   ├── git.groovy
│   ├── python.groovy
│   ├── test.groovy
│   └── report.groovy
│
├── requirements.txt
├── pytest.ini
├── tests/
│
└── ...
```

此时职责变成：

- Jenkinsfile：负责流程编排。
- workspace.groovy：负责工作空间管理。
- git.groovy：负责代码拉取。
- python.groovy：负责 Python 环境准备。
- test.groovy：负责测试命令生成和执行。
- report.groovy：负责测试报告处理。


这就是模块化拆分。

## **二、load 是什么？**

`load` 是 Jenkins Pipeline 提供的一个步骤，用于加载 Workspace 中的 Groovy 脚本。

基本语法：

```
def module = load 'jenkins/test.groovy'
```

这里有两个动作：

第一，Jenkins 从当前 Workspace 中找到 `jenkins/test.groovy`。

第二，执行这个 Groovy 文件，并将它最后返回的对象赋值给 `module`。

最重要的是第二点。

**load 加载的 Groovy 文件需要通过 return 暴露自己提供的函数。**

例如，创建 `jenkins/test.groovy`：

```
def runTests() {
    sh 'pytest'
}

def buildTestCommand() {
    return 'pytest -v'
}

return this
```

这里的 `this` 表示当前 Groovy 脚本对象。

在 Jenkinsfile 中：

```
def testModule = load 'jenkins/test.groovy'

testModule.runTests()
```

这样就可以调用独立文件中的函数。

## **三、逐步拆分你的项目**

我们先拆分测试执行模块。

### **1. 创建 test.groovy**

在 GitHub 项目根目录创建 `jenkins` 文件夹，然后创建 `test.groovy`。

```

def buildTestCommand() {
    def command = 'pytest -v --tb=no'

    if (params.TEST_SCOPE == 'smoke') {
        command += ' -m smoke'
    }

    command += ' --junitxml=reports/junit/junit.xml'
    command += ' --alluredir=reports/allure-results'

    return command
}


def runTests() {
    def testCommand = buildTestCommand()

    echo "执行测试命令：${testCommand}"

    sh testCommand
}


return this
```

这里有三个需要理解的 Groovy 知识点。

**知识点一：函数定义。** `def runTests()` 定义一个函数，和之前直接写在 Jenkinsfile 顶部的函数没有本质区别。

**知识点二：函数之间互相调用。** `runTests()` 可以直接调用同一个文件中的 `buildTestCommand()`。

**知识点三：return this。** 将当前脚本对象返回给 Jenkinsfile，使其能够通过 `testModule.runTests()` 调用函数。

### **2. Jenkinsfile 加载模块**

在 Jenkinsfile 的 `stages` 中，增加一个初始化阶段：

```
stage('Load Modules') {
    steps {
        script {
            testModule = load 'jenkins/test.groovy'
        }
    }
}
```

然后修改原来的 Run Tests Stage：

```
stage('Run Tests') {
    steps {
        catchError(
            buildResult: 'FAILURE',
            stageResult: 'FAILURE'
        ) {
            script {
                testModule.runTests()
            }
        }
    }
}
```

注意：`testModule` 必须在后续 Stage 可以访问，因此需要在 Pipeline 外层定义变量：

```
def testModule

pipeline {
    agent any

    // 其他配置
}
```

这里涉及 Declarative Pipeline 的作用域问题，先记住这个原则：**需要跨 Stage 使用的模块对象，应当在 Jenkinsfile 的外层定义，再在初始化阶段赋值。**

## **四、理解 load 的执行过程**

整个过程可以理解为：

![[Pasted image 20261202142253.png]]

这里有一个非常重要的执行顺序问题：

你必须先 Checkout，再执行 `load`。

因为 `load` 读取的是 Jenkins 当前 Workspace 中的文件。如果代码还没有拉取下来，Jenkins 就找不到 `jenkins/test.groovy`。

因此，你的 Pipeline 顺序应该是：

`Clean → Checkout → Load Modules → Install Dependencies → Prepare Allure History → Run Tests → Reports`

## **五、你需要注意的三个问题**

**1. load 不是 Shared Library。**

`load` 加载的是当前项目 Workspace 中的 Groovy 文件，通常跟随项目代码一起进行版本管理。

Shared Library 则是 Jenkins 层面的公共代码库，可以供多个 Jenkins Job 共享。

**2. load 并不自动隔离代码。**

加载的脚本仍然运行在 Jenkins Pipeline 的执行上下文中，可以使用 `sh`、`echo`、`params` 等 Pipeline 能力，但也受到 Jenkins CPS 和沙箱机制的约束。

**3. 不要在每个 Stage 重复 load。**

建议在专门的初始化 Stage 中加载模块，后续 Stage 直接使用模块对象。