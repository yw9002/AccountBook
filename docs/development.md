# 开发指南

## 目录
- [环境准备](#环境准备)
- [本地开发](#本地开发)
- [代码规范](#代码规范)
- [测试](#测试)
- [部署](#部署)

## 环境准备

### 1. Python 环境

确保安装了 Python 3.7 或更高版本：

```bash
python3 --version
```

### 2. 创建虚拟环境

```bash
# 创建虚拟环境
python3 -m venv venv

# 激活虚拟环境
# macOS/Linux:
source venv/bin/activate
# Windows:
venv\Scripts\activate
```

### 3. 安装依赖

```bash
# 生产环境依赖
pip install -r requirements.txt

# 开发环境依赖（可选）
pip install -r requirements-dev.txt
```

## 本地开发

### 1. 配置环境变量

复制 `.env.example` 为 `.env` 并修改配置：

```bash
cp .env.example .env
```

编辑 `.env` 文件，配置数据库连接等信息。

### 2. 数据库迁移

```bash
# 创建迁移文件
python manage.py makemigrations

# 执行迁移
python manage.py migrate
```

### 3. 创建超级用户（可选）

```bash
python manage.py createsuperuser
```

### 4. 启动开发服务器

```bash
# 默认端口 8000
python manage.py runserver

# 指定端口 80（与云托管一致）
python manage.py runserver 0.0.0.0:80
```

访问 http://localhost:8000 或 http://localhost:80

## 代码规范

### 1. 代码格式化

使用 Black 格式化代码：

```bash
black wxcloudrun/
```

使用 isort 整理导入：

```bash
isort wxcloudrun/
```

### 2. 代码检查

使用 Flake8 检查代码风格：

```bash
flake8 wxcloudrun/
```

使用 Pylint 检查代码质量：

```bash
pylint wxcloudrun/
```

### 3. 类型检查

使用 mypy 进行类型检查：

```bash
mypy wxcloudrun/
```

## 测试

### 1. 运行所有测试

```bash
python manage.py test
```

### 2. 运行特定测试

```bash
# 运行特定应用的测试
python manage.py test wxcloudrun

# 运行特定测试类
python manage.py test wxcloudrun.tests.UserTestCase

# 运行特定测试方法
python manage.py test wxcloudrun.tests.UserTestCase.test_create_user
```

### 3. 测试覆盖率

```bash
# 使用 pytest 运行测试并生成覆盖率报告
pytest --cov=wxcloudrun --cov-report=html

# 查看覆盖率报告
open htmlcov/index.html
```

## 部署

### 1. 构建Docker镜像

```bash
docker build -t accountbook-backend .
```

### 2. 本地运行Docker容器

```bash
docker run -p 80:80 \
  -e MYSQL_ADDRESS=your-db-host:3306 \
  -e MYSQL_USERNAME=your-username \
  -e MYSQL_PASSWORD=your-password \
  accountbook-backend
```

### 3. 推送到微信云托管

请参考[微信云托管文档](https://developers.weixin.qq.com/miniprogram/dev/wxcloudrun/)

## 常见问题

### 1. 数据库连接失败

检查环境变量配置是否正确：
- MYSQL_ADDRESS
- MYSQL_USERNAME  
- MYSQL_PASSWORD

### 2. 端口被占用

更换端口或停止占用端口的进程：

```bash
# 查看端口占用
lsof -i :80

# 停止进程
kill -9 <PID>
```

### 3. 依赖安装失败

尝试升级 pip：

```bash
pip install --upgrade pip
```

或使用国内镜像源：

```bash
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

## 相关文档

- [API 文档](./api/)
- [数据库设计](./database/)
- [Copilot 指令](../.github/copilot-instructions.md)
- [项目 README](../README.md)