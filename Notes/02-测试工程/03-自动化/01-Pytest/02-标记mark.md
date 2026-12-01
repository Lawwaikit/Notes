## 1. 什么是 Marks？

Marks 允许你为测试用例添加元数据。你可以通过标记来控制测试的执行逻辑（如跳过某些测试）或对测试进行逻辑分组（如区分冒烟测试和回归测试）。

## 2. 内置标记 (Built-in Marks)

pytest 提供了几个非常实用的内置标记：

| **标记**                     | **作用**    | **示例**                                                           |
| -------------------------- | --------- | ---------------------------------------------------------------- |
| `@pytest.mark.skip`        | 始终跳过该测试   | `@pytest.mark.skip(reason="尚未开发完成")`                             |
| `@pytest.mark.skipif`      | 满足特定条件时跳过 | `@pytest.mark.skipif(sys.platform == 'win32', reason="不在Win运行")` |
| `@pytest.mark.xfail`       | 预期该测试会失败  | `@pytest.mark.xfail(reason="已知Bug待修复")`                          |
| `@pytest.mark.parametrize` | 参数化测试     | _（已在主题二详细记录）_                                                    |

## 3. 自定义标记 (Custom Marks)

你可以根据业务需求自定义标签，以便过滤运行。
### 注册自定义标记

为了避免拼写错误或警告，建议在 `pytest.ini` 文件中注册你的自定义标记：

```Ini
# pytest.ini
[pytest]
markers =
    smoke: 冒烟测试用例
    regression: 回归测试用例
```

### 使用方法

```Python
import pytest

@pytest.mark.smoke
def test_login_process():
    assert True

@pytest.mark.regression
def test_complex_calculation():
    assert 1 + 1 == 2
```

### 运行特定标记的测试

在命令行中使用 `-m` 参数：

```Bash
# 只运行标记为 smoke 的测试
pytest -m smoke

# 运行标记为 smoke 且不含 regression 的测试
pytest -m "smoke and not regression"
```


---

[[03-参数化测试]]