# 提示词管理功能使用指南

## 功能概述

提示词管理功能为管理后台提供了完整的AI提示词组织和管理能力，包括：
- **分类管理**：创建和管理提示词分类（如流行音乐、摇滚、爵士等）
- **模板管理**：创建、编辑、删除提示词模板，支持变量替换
- **变量引擎**：使用`{{variable}}`语法创建动态提示词
- **公共API**：为小程序提供提示词查询接口

## 访问路径

### 管理后台
- **分类管理**：内容管理 > 分类管理 (`/content/categories`)
- **提示词管理**：内容管理 > 提示词管理 (`/content/prompts`)

## 分类管理

### 查看分类列表
1. 登录管理后台
2. 导航到"内容管理 > 分类管理"
3. 查看所有分类，包括：
   - 分类名称和图标
   - 启用/禁用状态
   - 关联的提示词数量
   - 创建时间和排序权重

### 创建分类
1. 点击页面右上角"添加分类"按钮
2. 填写表单：
   - **分类名称**（必填）：如"流行音乐"、"摇滚"
   - **分类描述**（可选）：如"适合流行音乐风格的创作提示词"
   - **图标**（可选）：Iconify图标名称，如`mdi:music-note`
   - **排序权重**（可选）：数字越小越靠前，默认0
   - **启用状态**：勾选表示立即启用
3. 点击"创建"按钮保存

### 编辑分类
1. 在分类卡片上悬停，显示操作按钮
2. 点击"编辑"按钮
3. 修改信息后点击"保存"

### 切换状态
- 点击"启用"或"禁用"按钮快速切换分类状态
- 禁用的分类不会在小程序端显示

### 删除分类
- **注意**：只有没有关联提示词的分类才能删除
- 点击"删除"按钮并确认
- 如需删除有提示词的分类，需先删除或移动所有关联的提示词

## 提示词管理

### 创建提示词
1. 导航到"内容管理 > 提示词管理"
2. 点击"添加提示词"
3. 填写表单：
   - **标题**（必填）：提示词的显示名称
   - **内容**（必填）：提示词的具体内容，支持变量语法
   - **分类**（必填）：从下拉列表选择分类
   - **标签**（可选）：添加多个标签便于检索
4. 点击"创建"保存

### 使用变量语法
提示词内容支持`{{variable}}`语法，用于动态替换内容：

**示例：**
```
创作一首{{genre}}风格的歌曲，主题是{{topic}}，情绪要{{mood}}
```

**调用时传入变量：**
```json
{
  "genre": "流行",
  "topic": "爱情",
  "mood": "温柔"
}
```

**生成结果：**
```
创作一首流行风格的歌曲，主题是爱情，情绪要温柔
```

## API接口

### 公共API（小程序使用）

#### 1. 获取活跃分类列表
```http
GET /api/public/prompt-category
```

**响应示例：**
```json
{
  "code": 200,
  "message": "success",
  "data": [
    {
      "id": 1,
      "name": "流行音乐",
      "description": "适合流行音乐风格的创作提示词",
      "icon": "mdi:music-note",
      "sortOrder": 10,
      "isActive": 1,
      "templates": []
    }
  ]
}
```

#### 2. 获取指定分类
```http
GET /api/public/prompt-category/:id
```

#### 3. 获取提示词列表
```http
GET /api/public/prompt-template/list?category=流行音乐
```

### 管理API（需要JWT认证）

#### 1. 获取所有分类
```http
GET /api/admin/prompt-category
Authorization: Bearer {token}
```

#### 2. 创建分类
```http
POST /api/admin/prompt-category
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "爵士",
  "description": "适合爵士风格的创作提示词",
  "icon": "mdi:saxophone",
  "sortOrder": 70,
  "isActive": true
}
```

#### 3. 更新分类
```http
PATCH /api/admin/prompt-category/:id
Authorization: Bearer {token}
Content-Type: application/json

{
  "description": "更新后的描述",
  "sortOrder": 80
}
```

#### 4. 删除分类
```http
DELETE /api/admin/prompt-category/:id
Authorization: Bearer {token}
```

#### 5. 切换分类状态
```http
POST /api/admin/prompt-category/:id/toggle
Authorization: Bearer {token}
```

## 变量替换引擎

### 工具函数

#### extractVariables()
从模板中提取所有变量名：
```typescript
import { extractVariables } from './utils/variable-replacer';

const template = "创作{{genre}}风格的{{topic}}歌曲";
const variables = extractVariables(template);
// 结果: ['genre', 'topic']
```

#### replaceVariables()
替换模板中的变量：
```typescript
import { replaceVariables } from './utils/variable-replacer';

const template = "创作{{genre}}风格的{{topic}}歌曲";
const context = { genre: "流行", topic: "爱情" };
const result = replaceVariables(template, context);
// 结果: "创作流行风格的爱情歌曲"
```

#### validateContext()
验证是否提供了所有必需的变量：
```typescript
import { validateContext } from './utils/variable-replacer';

const template = "创作{{genre}}风格的{{topic}}歌曲";
const context = { genre: "流行" }; // 缺少 topic
const validation = validateContext(template, context);
// 结果: { valid: false, missingVariables: ['topic'] }
```

## 数据库结构

### t_prompt_categories 表
```sql
CREATE TABLE `t_prompt_categories` (
  `id` INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  `name` VARCHAR(50) NOT NULL UNIQUE,
  `description` VARCHAR(200) DEFAULT NULL,
  `icon` VARCHAR(50) DEFAULT NULL,
  `sort_order` INT DEFAULT 0,
  `is_active` TINYINT DEFAULT 1,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### t_prompt_templates 表（新增字段）
```sql
ALTER TABLE `t_prompt_templates` 
ADD COLUMN `category_id` INT UNSIGNED DEFAULT NULL,
ADD COLUMN `variables` TEXT DEFAULT NULL,
ADD INDEX `idx_category_id` (`category_id`);
```

## 最佳实践

### 1. 分类命名
- 使用简洁清晰的名称（如"流行音乐"而非"流行音乐风格创作提示词"）
- 保持命名一致性（统一使用中文或英文）
- 避免特殊字符

### 2. 图标选择
- 推荐使用Material Design Icons（mdi:）系列
- 图标名称参考：https://icon-sets.iconify.design/mdi/
- 常用音乐图标：
  - `mdi:music-note` - 音符
  - `mdi:guitar-electric` - 电吉他
  - `mdi:piano` - 钢琴
  - `mdi:saxophone` - 萨克斯
  - `mdi:microphone` - 麦克风

### 3. 排序权重
- 建议以10为间隔设置（10, 20, 30...）
- 预留空间便于后续插入新分类
- 热门分类设置较小的权重

### 4. 提示词设计
- 内容清晰具体，避免模糊表述
- 合理使用变量，提高复用性
- 标签控制在3-5个为宜
- 定期查看使用统计，优化高频提示词

## 常见问题

### Q: 删除分类时提示"无法删除"？
**A:** 该分类下还有关联的提示词。需先删除或移动所有提示词到其他分类。

### Q: 分类图标不显示？
**A:** 检查图标名称格式是否正确（如`mdi:music-note`），确保使用Iconify支持的图标库。

### Q: 小程序端看不到新创建的分类？
**A:** 检查分类是否已启用（isActive=1），禁用的分类不会在公共API返回。

### Q: 变量替换不生效？
**A:** 确保：
1. 变量语法正确（`{{variable}}`双大括号）
2. 调用时传入了所有必需的变量
3. 变量名与模板中定义的一致

## 技术支持

如遇到问题，请查看：
- 后端日志：`backend/logs/`
- 前端控制台：浏览器开发者工具
- API文档：http://localhost:3000/api/docs（如已配置Swagger）

---

**版本：** v1.0  
**更新日期：** 2025-10-19  
**开发者：** Factory AI Assistant
