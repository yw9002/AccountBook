# 数据库设计文档

## 概述

本文档描述家庭记账小程序的数据库设计。

- 数据库类型：MySQL
- 字符集：UTF-8
- 引擎：InnoDB

## 数据库表结构

### 说明

数据库表结构将根据具体业务需求进行设计。

基本表包括：

1. **用户表 (users)** - 存储微信小程序用户信息
2. **账本表 (account_books)** - 存储账本基本信息
3. **账本成员表 (account_book_members)** - 存储账本成员关系
4. **分类表 (categories)** - 存储收支分类
5. **交易记录表 (transactions)** - 存储交易记录
6. **计数器表 (Counters)** - 示例表（已有）

## ER图

```
待补充 - 根据实际业务需求绘制
```

## 索引设计

### 原则

1. 为外键字段创建索引
2. 为常用查询条件创建索引
3. 为排序字段创建索引
4. 避免过度索引

### 索引列表

待根据实际表结构补充...

## 数据迁移

使用 Django 的 migration 系统管理数据库变更：

```bash
# 创建迁移文件
python manage.py makemigrations

# 查看迁移SQL
python manage.py sqlmigrate wxcloudrun 0001

# 执行迁移
python manage.py migrate

# 回滚迁移
python manage.py migrate wxcloudrun 0001
```

## 备份与恢复

### 备份

```bash
# 导出数据库
mysqldump -h $MYSQL_ADDRESS -u $MYSQL_USERNAME -p$MYSQL_PASSWORD accountbook > backup.sql
```

### 恢复

```bash
# 导入数据库
mysql -h $MYSQL_ADDRESS -u $MYSQL_USERNAME -p$MYSQL_PASSWORD accountbook < backup.sql
```

## 注意事项

1. 所有表必须使用 InnoDB 引擎
2. 所有表必须有主键
3. 所有表必须有 created_at 和 updated_at 字段
4. 敏感信息需要加密存储
5. 删除操作建议使用软删除（标记删除而不是物理删除）

---

**注意：** 详细的表结构设计将在实现数据模型后更新。