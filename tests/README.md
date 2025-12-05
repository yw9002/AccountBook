# 测试用例

## 说明

本目录用于存放测试文件。

## 测试结构

```
tests/
├── __init__.py
├── test_models.py      # 模型测试
├── test_views.py       # 视图测试
├── test_services.py    # 服务层测试
└── test_utils.py       # 工具函数测试
```

## 测试规范

### 1. 命名规范

- 测试文件以 `test_` 开头
- 测试类以 `Test` 开头
- 测试方法以 `test_` 开头

### 2. 测试示例

```python
from django.test import TestCase
from wxcloudrun.models import Counters


class CounterTestCase(TestCase):
    """计数器模型测试"""

    def setUp(self):
        """测试前准备"""
        self.counter = Counters.objects.create(count=1)

    def test_counter_creation(self):
        """测试创建计数器"""
        self.assertEqual(self.counter.count, 1)
        self.assertIsNotNone(self.counter.id)

    def test_counter_increment(self):
        """测试计数器递增"""
        self.counter.count += 1
        self.counter.save()
        self.assertEqual(self.counter.count, 2)

    def tearDown(self):
        """测试后清理"""
        pass
```

## 运行测试

```bash
# 运行所有测试
python manage.py test

# 运行特定测试文件
python manage.py test tests.test_models

# 运行特定测试类
python manage.py test tests.test_models.CounterTestCase

# 运行特定测试方法
python manage.py test tests.test_models.CounterTestCase.test_counter_creation

# 生成覆盖率报告
pytest --cov=wxcloudrun --cov-report=html
```

## 测试覆盖率要求

- 核心业务逻辑：>= 80%
- 工具函数：>= 90%
- 模型方法：>= 70%

---

**注意：** 具体测试用例将在开发过程中逐步添加。