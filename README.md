# Nature's Prophet（先知）- 个人信息助理

> 全局传送收集各平台信息，自然的呼唤召回任何记忆，掌控你的数字森林

## 项目说明

Furion是一个智能个人信息管理系统，统一管理你的日程、笔记、对话记录和待办事项，打造个人专属的数字记忆中心。

## 核心功能

### 📅 日程管理
- 日历视图与事件管理
- 智能提醒与通知
- 重复事件设置
- 与其他日历同步（Google/Outlook）

### 📝 笔记记录
- 富文本编辑器
- 标签分类与全文搜索
- 笔记关联与双向链接
- 支持Markdown格式

### 💬 对话归档（重点功能）
- **多平台支持**: ChatGPT、Claude、Gemini、文心一言等
- **自动同步**: 定期拉取各平台对话记录
- **统一搜索**: 跨平台搜索所有对话历史
- **智能标签**: 自动为对话打标签（技术、生活、学习等）
- **对话导出**: 支持PDF、Markdown、JSON等格式

### 🔍 信息检索
- 全局搜索（日程+笔记+对话）
- 语义搜索（基于向量的相似度搜索）
- 时间线视图
- 高级筛选器

### 🔔 智能提醒
- 日程提醒
- 待办事项跟踪
- 智能建议（基于历史行为）

### 🚀 内容创作与多平台分发（重点功能）
将收集和加工的信息，智能生成内容并发布到各大平台

#### 内容生成
- **AI辅助写作**: 基于笔记、对话记录自动生成文章草稿
- **模板库**: 知乎回答、小红书笔记、技术博客等模板
- **风格适配**: 自动调整文风适配不同平台
- **一键优化**: 标题优化、标签推荐、SEO优化

#### 支持的平台

| 平台 | 类型 | 内容格式 | 状态 |
|------|------|---------|------|
| **知乎** | 问答/文章 | 图文 | 计划中 |
| **Reddit** | 讨论帖 | 图文/链接 | 计划中 |
| **Medium** | 博客 | 图文 | 计划中 |
| **抖音** | 短视频 | 视频脚本 | 计划中 |
| **小红书** | 笔记 | 图文/短视频 | 计划中 |
| **Twitter/X** | 短内容 | 文字/图片 | 计划中 |
| **微信公众号** | 公众号文章 | 图文 | 计划中 |
| **掘金/博客园** | 技术博客 | 图文/Markdown | 计划中 |
| **B站** | 视频 | 视频脚本/专栏 | 计划中 |
| **GitHub** | 技术文档 | Markdown | 计划中 |

#### 工作流程

```
收集阶段          加工阶段              输出阶段
─────────────────────────────────────────────────────
对话记录    →    AI提取核心观点    →    生成文章草稿
笔记整理    →    内容重组优化      →    适配平台格式
灵感碎片    →    结构化和扩展      →    定时自动发布
日程事件    →    总结和复盘        →    多平台同步
```

#### 核心能力

1. **智能选题**: 基于热点和你的知识库推荐写作主题
2. **素材整理**: 从对话/笔记中自动提取可用素材
3. **多版本生成**: 同一内容生成不同平台的适配版本
   - 长文（知乎、Medium、公众号）
   - 短文（Twitter、小红书）
   - 视频脚本（抖音、B站）
4. **定时发布**: 预约发布时间，自动推送到各平台
5. **数据分析**: 追踪各平台阅读/点赞/评论数据
6. **互动管理**: 集中管理各平台评论和私信

#### 发布助手

- **格式自动转换**: Markdown → 知乎格式 → 小红书格式
- **图片处理**: 自动压缩、添加水印、生成封面
- **标签推荐**: 基于内容自动推荐话题标签
- **最佳时间**: 分析各平台最佳发布时间并建议

## 技术架构

```
Frontend (React/Vue + TailwindCSS)
    ↓
Backend API (FastAPI)
    ↓
Services
    ├─ Schedule Service (日程管理)
    ├─ Note Service (笔记管理)
    ├─ Conversation Service (对话归档) ⭐
    ├─ Search Service (全文/语义搜索)
    └─ Notification Service (提醒服务)
    ↓
Storage
    ├─ PostgreSQL (结构化数据)
    ├─ Qdrant/Milvus (向量数据库)
    └─ S3/MinIO (文件存储)

### 内容创作与分发架构

```
Content Pipeline
    ├─ Input (笔记/对话/灵感)
    ├─ AI Processor (GPT/Claude)
    │   ├─ 素材提取
    │   ├─ 内容生成
    │   ├─ 风格适配
    │   └─ 多版本输出
    ├─ Platform Adapters
    │   ├─ 知乎 Adapter
    │   ├─ Reddit Adapter
    │   ├─ 小红书 Adapter
    │   ├─ Twitter Adapter
    │   └─ ...
    └─ Publisher
        ├─ 定时任务
        ├─ 格式转换
        └─ 发布执行
```

## 对话归档详细设计

### 支持的平台

| 平台 | 同步方式 | 状态 |
|------|---------|------|
| ChatGPT | OpenAI API / 导出文件解析 | 计划中 |
| Claude | Anthropic API / 浏览器插件 | 计划中 |
| Gemini | Google API | 计划中 |
| 文心一言 | 导出文件解析 | 计划中 |
| 通义千问 | API / 导出文件解析 | 计划中 |
| 智谱AI | API | 计划中 |

### 数据模型

```python
class Conversation:
    id: str              # 唯一ID
    platform: str        # 来源平台
    title: str           # 对话标题
    created_at: datetime # 创建时间
    updated_at: datetime # 更新时间
    messages: List[Message]  # 消息列表
    tags: List[str]      # 标签
    summary: str         # AI生成的摘要
    embedding: Vector    # 向量嵌入

class Message:
    role: str            # user / assistant
    content: str         # 消息内容
    timestamp: datetime  # 时间戳
    model: str           # 使用的模型（可选）
```

### 核心能力

1. **自动同步**: 通过API或浏览器插件自动收集对话
2. **语义搜索**: "找一下我之前问过关于Docker配置的对话"
3. **智能标签**: 自动分类（代码、学习、生活、工作）
4. **对话摘要**: 为长对话生成简洁摘要
5. **知识提取**: 从对话中提取知识点保存到笔记

## 目录结构

```
.
├── frontend/           # 前端应用
├── backend/            # 后端API
├── plugins/            # 浏览器插件（对话收集）
├── sync/               # 平台同步脚本
├── docs/               # 文档
└── scripts/            # 运维脚本
```

## 快速开始

### 安装

```bash
pip install -r requirements.txt
```

### 配置

```bash
cp config.example.yaml config.yaml
# 编辑配置：数据库连接、各平台API密钥等
```

### 运行

```bash
# 启动后端
python -m furion server

# 启动前端
cd frontend && npm run dev
```

访问 http://localhost:3000 使用系统

## 路线图

- [ ] Phase 1: 基础架构 + 日程管理
- [ ] Phase 2: 笔记系统 + 全文搜索
- [ ] Phase 3: **对话归档核心功能** ⭐
- [ ] Phase 4: 语义搜索 + 智能标签
- [ ] Phase 5: 浏览器插件 + 移动端

## 隐私说明

- 所有数据本地存储，可选云端同步
- 对话内容加密存储
- 支持完全离线使用

---

**英雄**: Nature's Prophet（先知）
**创建日期**: 2026-02-08
**GitHub**: https://github.com/coo-2022/Furion
**License**: MIT
