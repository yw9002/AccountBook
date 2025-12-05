# GitHub Copilot 项目指令

本文档为家庭记账小程序后端服务（微信云托管Django版本）的开发规范和编码标准。

## 项目概述

- **项目名称**：家庭记账小程序后端服务
- **技术栈**：Python 3.7+, Django 3.2+, MySQL
- **部署环境**：微信云托管
- **仓库地址**：https://github.com/yw9002/AccountBook.git

## 核心原则

1. **严格遵循微信云托管规范**
2. **保持代码简洁、可读、可维护**
3. **优先考虑性能和安全性**
4. **完善的错误处理和日志记录**
5. **RESTful API设计规范**

---

## 一、微信云托管规范要求

### 1.1 容器配置规范

- **端口**：必须使用 80 端口（`container.config.json` 和 `Dockerfile` 中配置必须一致）
- **启动命令**：`python3 manage.py runserver 0.0.0.0:80`
- **健康检查**：应用需提供健康检查接口（推荐 `/health`）
- **环境变量**：
  - `MYSQL_ADDRESS`：数据库地址
  - `MYSQL_USERNAME`：数据库用户名
  - `MYSQL_PASSWORD`：数据库密码
  - 其他环境变量通过云托管控制台配置

### 1.2 Dockerfile 最佳实践

- 使用 Alpine 基础镜像（体积小）
- 使用国内镜像源加速构建
- 合理使用层缓存
- 安装依赖后清理缓存
- 设置正确的时区（Asia/Shanghai）
- 不要在 Dockerfile 中硬编码敏感信息

### 1.3 数据库规范

- 使用云托管提供的 MySQL 数据库
- 通过环境变量获取数据库连接信息
- 启用数据库连接池
- 合理设置超时时间
- 迁移文件必须可回滚

---

## 二、Django 开发规范

### 2.1 项目结构

```
AccountBook/
├── .github/
│   └── copilot-instructions.md    # Copilot指令文件
├── docs/                           # 项目文档
│   ├── api/                       # API文档
│   ├── database/                  # 数据库设计文档
│   └── development.md             # 开发指南
├── wxcloudrun/                    # Django主应用
│   ├── migrations/                # 数据库迁移
│   ├── models.py                  # 数据模型
│   ├── views.py                   # 视图函数
│   ├── urls.py                    # URL路由
│   ├── settings.py                # 项目配置
│   ├── serializers.py             # 序列化器（新增）
│   ├── services.py                # 业务逻辑层（新增）
│   ├── utils.py                   # 工具函数（新增）
│   └── middlewares.py             # 中间件（新增）
├── tests/                         # 测试文件
├── logs/                          # 日志目录（.gitignore）
├── Dockerfile                     # Docker镜像构建
├── container.config.json          # 云托管配置
├── requirements.txt               # 生产环境依赖
├── requirements-dev.txt           # 开发环境依赖
├── manage.py                      # Django管理工具
└── README.md                      # 项目说明
```

### 2.2 代码风格

#### Python 代码规范

- **遵循 PEP 8 标准**
- 使用 4 个空格缩进
- 行宽限制：120 字符
- 使用有意义的变量名（避免单字母变量）
- 类名使用大驼峰（`UserProfile`）
- 函数/变量名使用小写下划线（`get_user_info`）
- 常量使用大写下划线（`MAX_RETRY_COUNT`）

#### 命名约定

```python
# 模型类
class AccountBook(models.Model):
    pass

# 视图函数
def create_transaction(request):
    pass

# 服务类方法
class TransactionService:
    def calculate_monthly_total(self, account_book_id, month):
        pass

# 常量
API_VERSION = 'v1'
DEFAULT_PAGE_SIZE = 20
```

#### 导入顺序

```python
# 1. 标准库
import json
import logging
from datetime import datetime

# 2. 第三方库
from django.db import models
from django.http import JsonResponse

# 3. 本地模块
from wxcloudrun.models import User, Transaction
from wxcloudrun.utils import format_response
```

### 2.3 模型（Models）规范

```python
class Transaction(models.Model):
    """交易记录模型
    
    用于记录用户的收入、支出和转账信息
    """
    # 1. 字段定义（按重要性排序）
    type = models.CharField(
        max_length=20,
        choices=[('income', '收入'), ('expense', '支出')],
        verbose_name='交易类型'
    )
    amount = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        verbose_name='金额'
    )
    
    # 2. 元数据
    class Meta:
        db_table = 'transactions'
        verbose_name = '交易记录'
        verbose_name_plural = '交易记录'
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['user', '-created_at']),
        ]
    
    # 3. 字符串表示
    def __str__(self):
        return f"{self.description} - {self.amount}"
    
    # 4. 实例方法
    def is_expense(self):
        return self.type == 'expense'
```

### 2.4 视图（Views）规范

```python
import logging
from django.http import JsonResponse
from django.views.decorators.http import require_http_methods

logger = logging.getLogger('log')

@require_http_methods(["GET", "POST"])
def transaction_list(request):
    """
    交易记录列表接口
    
    GET: 获取交易记录列表
    POST: 创建新交易记录
    
    Args:
        request: Django请求对象
        
    Returns:
        JsonResponse: 标准响应格式
    """
    try:
        if request.method == 'GET':
            return get_transactions(request)
        elif request.method == 'POST':
            return create_transaction(request)
    except Exception as e:
        logger.error(f'交易记录接口错误: {str(e)}', exc_info=True)
        return JsonResponse({
            'code': -1,
            'errorMsg': '服务器内部错误',
            'data': None
        }, status=500)
```

### 2.5 响应格式规范

**统一的API响应格式**：

```python
# 成功响应
{
    "code": 0,
    "errorMsg": "",
    "data": {
        # 实际数据
    }
}

# 错误响应
{
    "code": -1,  # 或具体错误码
    "errorMsg": "错误描述信息",
    "data": None
}

# 分页响应
{
    "code": 0,
    "errorMsg": "",
    "data": {
        "list": [],
        "total": 100,
        "page": 1,
        "pageSize": 20,
        "totalPages": 5
    }
}
```

**错误码规范**：

```python
# 通用错误码
ERROR_CODES = {
    0: '成功',
    -1: '系统错误',
    1001: '参数错误',
    1002: '数据不存在',
    1003: '权限不足',
    2001: '用户未登录',
    2002: '用户不存在',
    3001: '账本不存在',
    3002: '非账本成员',
    4001: '分类不存在',
    5001: '交易记录不存在',
}
```

### 2.6 日志规范

```python
import logging

logger = logging.getLogger('log')

# 不同级别的日志使用场景
logger.debug('调试信息：变量值、流程跟踪')
logger.info('正常信息：请求处理、操作成功')
logger.warning('警告信息：异常但不影响运行')
logger.error('错误信息：业务错误、异常捕获')
logger.critical('严重错误：系统级别错误')

# 日志格式示例
logger.info(f'用户 {user_id} 创建账本成功，账本ID: {book_id}')
logger.error(f'获取交易记录失败，账本ID: {book_id}，错误: {str(e)}', exc_info=True)
```

### 2.7 数据库操作规范

```python
# ✅ 推荐：使用 select_related 和 prefetch_related 减少查询
transactions = Transaction.objects.select_related(
    'user', 'category'
).filter(
    account_book_id=book_id
).order_by('-created_at')

# ✅ 推荐：使用 only() 或 defer() 限制字段
users = User.objects.only('id', 'nickname', 'avatar_url')

# ✅ 推荐：使用 exists() 检查存在
if Transaction.objects.filter(id=trans_id).exists():
    pass

# ✅ 推荐：使用 bulk_create 批量创建
Transaction.objects.bulk_create(transactions_list)

# ✅ 推荐：使用事务保证数据一致性
from django.db import transaction

@transaction.atomic
def transfer_money(from_account, to_account, amount):
    # 数据库操作
    pass

# ❌ 避免：N+1 查询问题
for trans in transactions:
    print(trans.user.nickname)  # 每次循环都查询数据库
```

---

## 三、安全规范

### 3.1 输入验证

```python
# 使用 Django 的验证器
from django.core.validators import validate_email, MinValueValidator

# 或使用第三方库如 marshmallow、pydantic
from marshmallow import Schema, fields, validate

class TransactionSchema(Schema):
    amount = fields.Decimal(required=True, validate=validate.Range(min=0.01))
    description = fields.Str(required=True, validate=validate.Length(max=200))
```

### 3.2 SQL注入防护

```python
# ✅ 推荐：使用 ORM 查询
User.objects.filter(username=username)

# ✅ 推荐：使用参数化查询
from django.db import connection
cursor = connection.cursor()
cursor.execute("SELECT * FROM users WHERE username = %s", [username])

# ❌ 避免：字符串拼接
cursor.execute(f"SELECT * FROM users WHERE username = '{username}'")
```

### 3.3 敏感信息保护

```python
# ❌ 不要在代码中硬编码密钥
SECRET_KEY = 'hard-coded-secret'  # 禁止

# ✅ 从环境变量读取
import os
SECRET_KEY = os.environ.get('SECRET_KEY')
MYSQL_PASSWORD = os.environ.get('MYSQL_PASSWORD')
```

---

## 四、测试规范

### 4.1 单元测试

```python
from django.test import TestCase
from wxcloudrun.models import User, AccountBook

class AccountBookTestCase(TestCase):
    """账本模型测试"""
    
    def setUp(self):
        """测试前准备"""
        self.user = User.objects.create(
            openid='test_openid',
            nickname='测试用户'
        )
    
    def test_create_account_book(self):
        """测试创建账本"""
        book = AccountBook.objects.create(
            name='我的账本',
            owner=self.user
        )
        self.assertEqual(book.name, '我的账本')
        self.assertEqual(book.owner, self.user)
    
    def tearDown(self):
        """测试后清理"""
        pass
```

### 4.2 测试覆盖率要求

- 核心业务逻辑：>= 80%
- 工具函数：>= 90%
- 模型方法：>= 70%

---

## 五、性能优化

### 5.1 数据库查询优化

- 使用 `select_related()` 和 `prefetch_related()`
- 避免在循环中执行查询
- 合理使用索引
- 使用 `iterator()` 处理大量数据
- 使用 `only()` 和 `defer()` 限制字段

### 5.2 缓存策略

```python
from django.core.cache import cache

# 缓存查询结果
def get_user_info(user_id):
    cache_key = f'user_info_{user_id}'
    user_info = cache.get(cache_key)
    
    if user_info is None:
        user = User.objects.get(id=user_id)
        user_info = serialize_user(user)
        cache.set(cache_key, user_info, timeout=3600)
    
    return user_info
```

---

## 六、Git 提交规范

### 6.1 提交信息格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

### 6.2 Type 类型

- `feat`: 新功能
- `fix`: 修复bug
- `docs`: 文档更新
- `style`: 代码格式调整
- `refactor`: 重构
- `test`: 测试相关
- `chore`: 构建/工具变动

### 6.3 示例

```
feat(transaction): 添加交易记录导出功能

- 支持导出为Excel格式
- 支持按时间范围筛选
- 支持按分类筛选

Closes #123
```

---

## 七、API 设计规范

### 7.1 RESTful 规范

```
GET    /api/v1/transactions       # 获取列表
POST   /api/v1/transactions       # 创建记录
GET    /api/v1/transactions/:id   # 获取详情
PUT    /api/v1/transactions/:id   # 更新记录
DELETE /api/v1/transactions/:id   # 删除记录
```

### 7.2 URL 命名规范

- 使用小写字母
- 使用中划线分隔（kebab-case）
- 使用复数形式
- 避免使用动词

---

## 八、开发工作流

### 8.1 开发前

1. 拉取最新代码：`git pull origin master`
2. 创建功能分支：`git checkout -b feat/xxx`
3. 阅读相关文档和现有代码

### 8.2 开发中

1. 遵循本规范编写代码
2. 编写必要的注释和文档字符串
3. 进行单元测试
4. 提交前进行代码格式检查

### 8.3 开发后

1. 运行测试：`python manage.py test`
2. 检查代码风格：`flake8 wxcloudrun/`
3. 提交代码并推送
4. 创建Pull Request

---

## 九、常用命令

### 9.1 Django 命令

```bash
# 创建迁移文件
python manage.py makemigrations

# 执行迁移
python manage.py migrate

# 创建超级用户
python manage.py createsuperuser

# 运行开发服务器
python manage.py runserver 0.0.0.0:80

# 运行测试
python manage.py test

# 进入Django Shell
python manage.py shell
```

### 9.2 Docker 命令

```bash
# 构建镜像
docker build -t accountbook-backend .

# 运行容器
docker run -p 80:80 accountbook-backend

# 查看日志
docker logs <container_id>
```

---

## 十、注意事项

### ⚠️ 重要提醒

1. **不要修改 Dockerfile 的端口配置**（必须是 80）
2. **不要在代码中硬编码数据库连接信息**
3. **所有敏感信息通过环境变量配置**
4. **修改数据库结构后必须创建迁移文件**
5. **API 变更需要更新文档**
6. **不要提交 logs/ 目录和 *.pyc 文件**

### 📋 检查清单

在提交代码前，请确认：

- [ ] 代码符合 PEP 8 规范
- [ ] 添加了必要的注释和文档字符串
- [ ] 编写了单元测试
- [ ] 更新了相关文档
- [ ] 测试通过
- [ ] 日志记录完善
- [ ] 错误处理完整

---

## 十一、资源链接

- [Django 官方文档](https://docs.djangoproject.com/)
- [微信云托管文档](https://developers.weixin.qq.com/miniprogram/dev/wxcloudrun/)
- [PEP 8 风格指南](https://peps.python.org/pep-0008/)
- [项目README](../README.md)

---

**最后更新**：2025年12月5日