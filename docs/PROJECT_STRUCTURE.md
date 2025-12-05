# 项目结构说明

## 完整目录结构

```
AccountBook/
├── .github/                        # GitHub 配置
│   └── copilot-instructions.md    # Copilot 开发规范和指令
├── .editorconfig                   # 编辑器配置
├── .env.example                    # 环境变量示例
├── .flake8                         # Flake8 代码检查配置
├── .gitignore                      # Git 忽略文件
├── Dockerfile                      # Docker 镜像构建文件
├── Dockerfile.backup               # Dockerfile 备份（不提交）
├── LICENSE                         # 开源协议
├── README.md                       # 项目说明
├── container.config.json           # 云托管容器配置
├── container.config.json.backup    # 配置备份（不提交）
├── manage.py                       # Django 管理工具
├── pyproject.toml                  # Python 项目配置（Black, isort, pytest等）
├── requirements.txt                # 生产环境依赖
├── requirements-dev.txt            # 开发环境依赖
├── docs/                           # 项目文档
│   ├── api/                       # API 文档
│   │   └── README.md              # API 接口说明
│   ├── database/                  # 数据库设计文档
│   │   └── README.md              # 数据库表结构说明
│   └── development.md             # 开发指南
├── logs/                           # 日志目录（.gitignore）
├── tests/                          # 测试目录
│   ├── __init__.py
│   ├── README.md                  # 测试说明
│   ├── test_models.py             # 模型测试（待添加）
│   ├── test_views.py              # 视图测试（待添加）
│   └── test_utils.py              # 工具测试（待添加）
└── wxcloudrun/                    # Django 主应用
    ├── __init__.py
    ├── apps.py                    # 应用配置
    ├── asgi.py                    # ASGI 配置
    ├── wsgi.py                    # WSGI 配置
    ├── settings.py                # 项目配置
    ├── urls.py                    # URL 路由
    ├── models.py                  # 数据模型
    ├── views.py                   # 视图函数
    ├── migrations/                # 数据库迁移
    │   └── __init__.py
    ├── templates/                 # HTML 模板
    │   └── index.html
    ├── serializers.py             # 序列化器（待添加）
    ├── services.py                # 业务逻辑层（待添加）
    ├── utils.py                   # 工具函数（待添加）
    └── middlewares.py             # 中间件（待添加）
```

## 文件说明

### 配置文件

| 文件 | 说明 |
|------|------|
| `.editorconfig` | 统一编辑器代码格式规范 |
| `.env.example` | 环境变量配置示例 |
| `.flake8` | Python 代码风格检查配置 |
| `.gitignore` | Git 版本控制忽略文件列表 |
| `pyproject.toml` | Python 项目配置（Black、isort、pytest等） |
| `Dockerfile` | Docker 镜像构建配置 |
| `container.config.json` | 微信云托管容器配置 |

### 依赖文件

| 文件 | 说明 |
|------|------|
| `requirements.txt` | 生产环境 Python 依赖包 |
| `requirements-dev.txt` | 开发环境 Python 依赖包 |

### 文档文件

| 文件 | 说明 |
|------|------|
| `README.md` | 项目总体说明 |
| `.github/copilot-instructions.md` | Copilot 开发规范和编码标准 |
| `docs/development.md` | 开发指南 |
| `docs/api/README.md` | API 接口文档 |
| `docs/database/README.md` | 数据库设计文档 |
| `tests/README.md` | 测试说明文档 |

### Django 应用文件

| 文件 | 说明 |
|------|------|
| `manage.py` | Django 命令行管理工具 |
| `wxcloudrun/settings.py` | Django 项目配置 |
| `wxcloudrun/urls.py` | URL 路由配置 |
| `wxcloudrun/models.py` | 数据模型定义 |
| `wxcloudrun/views.py` | 视图函数 |
| `wxcloudrun/migrations/` | 数据库迁移文件 |

## 待添加的文件

根据项目开发需要，将逐步添加：

1. **wxcloudrun/serializers.py** - 数据序列化器
2. **wxcloudrun/services.py** - 业务逻辑服务层
3. **wxcloudrun/utils.py** - 工具函数
4. **wxcloudrun/middlewares.py** - 自定义中间件
5. **tests/test_*.py** - 各类测试文件

## 开发规范

所有开发工作请遵循 `.github/copilot-instructions.md` 中定义的规范：

- 代码风格遵循 PEP 8
- 提交信息遵循 Conventional Commits
- API 设计遵循 RESTful 规范
- 数据库操作遵循 Django ORM 最佳实践

## 快速开始

查看 `docs/development.md` 获取详细的开发指南。

---

**最后更新**：2025年12月5日