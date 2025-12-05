# API 文档

## 基本信息

- 基础URL: `https://your-domain.com/api`
- API版本: `v1`
- 数据格式: `JSON`
- 字符编码: `UTF-8`

## 响应格式

所有API响应遵循统一格式：

### 成功响应

```json
{
  "code": 0,
  "errorMsg": "",
  "data": {
    // 实际数据
  }
}
```

### 错误响应

```json
{
  "code": -1,
  "errorMsg": "错误描述信息",
  "data": null
}
```

### 分页响应

```json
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

## 错误码

| 错误码 | 说明 |
|--------|------|
| 0 | 成功 |
| -1 | 系统错误 |
| 1001 | 参数错误 |
| 1002 | 数据不存在 |
| 1003 | 权限不足 |
| 2001 | 用户未登录 |
| 2002 | 用户不存在 |
| 3001 | 账本不存在 |
| 3002 | 非账本成员 |
| 4001 | 分类不存在 |
| 5001 | 交易记录不存在 |

## API 接口列表

### 1. 计数器接口（示例）

#### 获取计数

```
GET /api/count
```

**响应示例：**

```json
{
  "code": 0,
  "data": 42
}
```

#### 更新计数

```
POST /api/count
Content-Type: application/json
```

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| action | string | 是 | inc-增加, clear-清零 |

**请求示例：**

```json
{
  "action": "inc"
}
```

**响应示例：**

```json
{
  "code": 0,
  "data": 43
}
```

---

## 后续接口

以下接口将在开发过程中逐步添加：

### 用户相关
- POST /api/v1/auth/login - 用户登录
- POST /api/v1/auth/register - 用户注册
- GET /api/v1/users/profile - 获取用户信息
- PUT /api/v1/users/profile - 更新用户信息

### 账本相关
- GET /api/v1/account-books - 获取账本列表
- POST /api/v1/account-books - 创建账本
- GET /api/v1/account-books/:id - 获取账本详情
- PUT /api/v1/account-books/:id - 更新账本
- DELETE /api/v1/account-books/:id - 删除账本

### 交易记录相关
- GET /api/v1/transactions - 获取交易记录列表
- POST /api/v1/transactions - 创建交易记录
- GET /api/v1/transactions/:id - 获取交易记录详情
- PUT /api/v1/transactions/:id - 更新交易记录
- DELETE /api/v1/transactions/:id - 删除交易记录

### 分类相关
- GET /api/v1/categories - 获取分类列表
- POST /api/v1/categories - 创建分类
- PUT /api/v1/categories/:id - 更新分类
- DELETE /api/v1/categories/:id - 删除分类

### 统计相关
- GET /api/v1/statistics/summary - 获取统计概览
- GET /api/v1/statistics/monthly - 获取月度统计
- GET /api/v1/statistics/category - 获取分类统计

---

**注意：** 详细的接口文档将在实现具体功能后更新。