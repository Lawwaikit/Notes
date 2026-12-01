`pytest.ini` 是 pytest 框架最核心、优先级最高的配置文件，用于集中管理测试发现规则、运行参数、日志及自定义标记等，避免每次在命令行重复输入参数。

```ini
[pytest]

addopts= -v --tb=short
#配置执行的用例位置
testpaths = ./testcases  
#配置修改默认的模块规则
python_files = test_*.py 
#配置修改默认的类规则
python_classes = Test*   
#配置修改默认的用例规则
python_functions = test_*

#标记
markers=
	smoke：冒烟测试用例
	product_manage：商品管理
	user_manager：用户管理
```

### 常用核心配置项

以下配置可以直接复制使用，根据项目情况微调：

|配置项|作用说明|推荐示例|
|---|---|---|
|**testpaths**|限定 pytest 搜索测试的起始目录，加快收集速度|`tests`|
|**python_files**|自定义识别为测试文件的命名规则|`test_*.py *_test.py`|
|**addopts**|设置默认附加的命令行参数（如详细输出、简短报错）|`-v --tb=short`|
|**markers**|**必须注册**自定义标记，否则会出现警告|`slow: 慢速测试`|
|**norecursedirs**|忽略不需要递归查找的目录（如虚拟环境）|`.git __pycache__ venv`|
|**log_cli**|开启实时控制台日志输出|`true`|
### 关键配置详解

**1. 注册自定义标记**  
若代码中使用了 `@pytest.mark.slow` 但未在配置中声明，pytest 会抛出 `PytestUnknownMarkWarning`。通过在 `pytest.ini` 中定义可消除警告，并支持通过 `-m "not slow"` 灵活筛选测试 。[](https://cloud.tencent.cn/developer/article/2692058?policyId=1004#1)[](https://github.com/sickn33/agentic-awesome-skills/blob/12c0d66d3c007b8109edb0e7211812119be09d84/plugins/agentic-awesome-skills-claude/skills/pytest-skill/reference/playbook.md)

ini

[pytest]
markers =
    slow: 标记运行缓慢的测试
    smoke: 冒烟测试

**2. 配置日志输出**  
无需安装插件，直接在 ini 中即可开启控制台或文件日志 。[](https://cloud.tencent.cn/developer/article/2692058?policyId=1004#1)

ini

[pytest]
log_cli = true
log_cli_level = INFO
log_cli_format = %(asctime)s [%(levelname)s] %(message)s

**3. 严格模式（推荐）**  
启用严格标记检查，防止因拼写错误导致标记未生效却未被发现 。[](https://github.com/tangledgroup/tangled-skills/blob/main/.agents/skills-python/pytest-9-1-0/references/04-cli-and-configuration.md#1)[](https://github.com/sickn33/agentic-awesome-skills/blob/12c0d66d3c007b8109edb0e7211812119be09d84/plugins/agentic-awesome-skills-claude/skills/pytest-skill/reference/playbook.md)

ini

[pytest]
addopts = --strict-markers

### 排查与优先级

- **配置未生效**：检查文件名是否为 `pytest.ini`，且是否位于你运行 pytest 命令时的**根目录**。若使用了 `-c` 参数指定了其他配置，则会覆盖此文件 。[](https://pytest.org/en/latest/reference/customize.html#adding-default-options)[](https://pytest.cn/en/stable/reference/customize.html#configfiles)
    
- **优先级顺序**：`pytest.toml` / `.pytest.toml` > **`pytest.ini` / `.pytest.ini`** > `pyproject.toml` > `tox.ini` > `setup.cfg`。如果项目里同时存在多个配置文件，只有优先级最高的那一个会被完整读取，**不会**合并 。