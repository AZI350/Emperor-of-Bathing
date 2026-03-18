# 浴皇大帝 - 洗浴中心评测系统

## 系统简介

这是一个专业的洗浴中心评测系统，支持：
- 多人协作评测
- 自定义问题/福利/设施选项
- 实时评分计算
- 数据持久化存储
- 评测排名展示

## 系统架构

```
洗浴评估/
├── 浴皇大帝(3).html    # 前端页面
├── backend/            # 后端API服务
│   ├── package.json    # 项目依赖
│   ├── server.js       # Express服务器
│   └── reviews.db      # SQLite数据库（自动创建）
└── README.md           # 使用说明
```

## 安装步骤

### 1. 安装Node.js
确保已安装Node.js（建议v14+）
下载地址：https://nodejs.org/

### 2. 安装后端依赖

```bash
cd backend
npm install
```

### 3. 启动后端服务器

```bash
# 开发模式（带热重载）
npm run dev

# 生产模式
npm start
```

服务器启动后，会显示：
```
服务器运行在 http://localhost:3000
API地址: http://localhost:3000/api
```

### 4. 访问前端页面

打开浏览器访问：http://localhost:3000

或者直接双击打开 `浴皇大帝(3).html` 文件

## 功能说明

### 1. 评测流程

1. **基本信息**
   - 选择评测人
   - 输入店铺名称
   - 选择城市和区县
   - 选择价格区间

2. **环境评测**
   - 选择发现的问题（可多选）
   - **自定义问题**：点击"其他问题"，输入问题描述并选择严重程度

3. **福利与设施**
   - 选择提供的福利（可多选）
   - **自定义福利**：点击"其他福利"，输入福利描述并选择价值
   - 选择娱乐设施（可多选）
   - **自定义设施**：点击"其他设施"，输入设施描述并选择价值

4. **查看结果**
   - 系统自动计算各项评分
   - 显示综合等级（A+ ~ D）
   - 保存评测记录到服务器

### 2. 评分规则

#### 环境评分（40%权重）
- 基础分：100分
- 预设问题扣分：-3 ~ -15分
- 自定义问题扣分：-3 / -6 / -10分

#### 福利评分（15%权重）
- 预设福利加分：2 ~ 10分
- 自定义福利加分：2 / 5 / 8分
- 按比例换算为百分制

#### 设施评分（15%权重）
- 预设设施加分：3 ~ 9分
- 自定义设施加分：2 / 5 / 8分
- 按比例换算为百分制

#### 性价比评分（30%权重）
- 基础分：100 - 价格×0.5
- 福利数量加分：最多+10分
- 设施数量加分：最多+10分
- 问题数量减分：最多-30分

#### 综合评分
```
综合分 = 环境×0.4 + 性价比×0.3 + 福利×0.15 + 设施×0.15
```

### 3. 等级划分

| 分数 | 等级 | 评价 |
|------|------|------|
| 95+ | A+ | 至尊洗浴体验 |
| 90-94 | A | 顶级洗浴体验 |
| 85-89 | A- | 优秀洗浴体验 |
| 80-84 | B+ | 良好洗浴体验 |
| 75-79 | B | 中等洗浴体验 |
| 70-74 | B- | 一般洗浴体验 |
| 65-69 | C+ | 及格洗浴体验 |
| 60-64 | C | 较差洗浴体验 |
| <60 | D | 不推荐 |

## API接口文档

### 基础URL
```
http://localhost:3000/api
```

### 接口列表

#### 1. 获取所有评测记录
```http
GET /api/reviews
```

**响应示例：**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "reviewer": "张三",
      "shop": "XX洗浴中心",
      "city": "沈阳",
      "district": "和平区",
      "price": 85,
      "env_score": 85,
      "welfare_score": 90,
      "facility_score": 75,
      "value_score": 80,
      "final_score": 84,
      "grade": "B+",
      "issues": ["locker_smell"],
      "welfare": ["fruit", "drinks"],
      "facilities": ["cinema"],
      "created_at": "2024-01-15 10:30:00"
    }
  ]
}
```

#### 2. 获取评测排名
```http
GET /api/rankings
```

按综合评分降序排列

#### 3. 创建评测记录
```http
POST /api/reviews
Content-Type: application/json

{
  "reviewer": "评测人姓名",
  "shop": "店铺名称",
  "city": "城市",
  "district": "区县",
  "price": 85,
  "envScore": 85,
  "welfareScore": 90,
  "facilityScore": 75,
  "valueScore": 80,
  "finalScore": 84,
  "grade": "B+",
  "issues": ["locker_smell"],
  "welfare": ["fruit"],
  "facilities": ["cinema"],
  "otherIssues": [{"text": "自定义问题", "score": -6}],
  "otherWelfare": [{"text": "自定义福利", "score": 5}],
  "otherFacilities": [{"text": "自定义设施", "score": 5}],
  "comment": "评价评语"
}
```

#### 4. 删除评测记录
```http
DELETE /api/reviews/:id
```

#### 5. 获取统计数据
```http
GET /api/stats
```

**响应示例：**
```json
{
  "success": true,
  "data": {
    "totalReviews": 10,
    "averageScore": 82,
    "gradeDistribution": [
      {"grade": "A+", "count": 2},
      {"grade": "A", "count": 3}
    ]
  }
}
```

## 常见问题

### Q1: 后端启动失败怎么办？

**检查步骤：**
1. 确认Node.js已安装：`node -v`
2. 确认依赖已安装：`cd backend && npm install`
3. 检查端口3000是否被占用
4. 查看错误日志

### Q2: 前端无法连接后端？

**解决方案：**
1. 确认后端服务已启动
2. 检查浏览器控制台网络请求
3. 确认API地址配置正确（默认http://localhost:3000/api）
4. 检查是否有跨域问题

### Q3: 如何修改端口号？

修改 `backend/server.js` 文件：
```javascript
const PORT = process.env.PORT || 3000;  // 修改这里的数字
```

同时修改前端代码中的API地址：
```javascript
this.apiBaseUrl = 'http://localhost:3000/api';  // 修改端口号
```

### Q4: 数据库文件在哪里？

数据库文件 `reviews.db` 会自动在 `backend` 目录下创建。

如需重置数据，直接删除该文件即可。

### Q5: 如何备份数据？

直接复制 `backend/reviews.db` 文件即可备份所有数据。

## 技术栈

- **前端**: HTML5 + Tailwind CSS + Vanilla JavaScript
- **后端**: Node.js + Express
- **数据库**: SQLite3
- **API**: RESTful API + Fetch API

## 更新日志

### v1.0.0
- ✨ 初始版本发布
- ✨ 支持基础评测功能
- ✨ 支持自定义选项
- ✨ 后端数据持久化
- ✨ 评测排名功能

## 许可证

MIT License
