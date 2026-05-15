# 提示词库 💡

一个精美的 AI 提示词分享平台，帮助用户发现、收藏和分享最佳的 AI 提示词模板。

![提示词库](screenshot.png)

## 🚀 功能特色

- **丰富的提示词库** - 12+ 精选提示词模板，涵盖 8 大类别
- **智能搜索** - 快速搜索标题、描述和内容
- **分类筛选** - 按类别浏览：写作、编程、营销、教育、设计、商业、翻译、创意
- **一键复制** - 快速复制提示词到剪贴板
- **点赞收藏** - 标记喜欢的提示词，数据本地持久化
- **详情模态框** - 查看完整的提示词内容
- **实时统计** - 显示提示词总数、分类数量、点赞数和活跃用户
- **响应式设计** - 完美支持桌面、平板和移动设备

## 📊 提示词分类

### 写作类
- 专业文章撰写助手
- SEO 优化文章

### 编程类
- 代码审查专家
- API 文档生成器

### 营销类
- 社交媒体内容策划
- 电子邮件营销模板

### 教育类
- 个性化学习计划制定
- 互动式课程设计

### 设计类
- UI/UX 设计评审

### 商业类
- 商业计划书撰写

### 翻译类
- 专业文档翻译

### 创意类
- 创意头脑风暴

## 🛠️ 技术栈

- **HTML5** - 语义化标记
- **CSS3** - 现代样式和动画
- **Alpine.js** - 轻量级响应式框架
- **LocalStorage** - 数据持久化
- **Clipboard API** - 一键复制功能

## 📦 安装和运行

### 方法 1：直接打开
```bash
# 克隆仓库
git clone https://github.com/rickyananda/prompt-library.git
cd prompt-library

# 直接在浏览器中打开
open index.html
```

### 方法 2：本地服务器
```bash
# 使用 Python
python3 -m http.server 8000

# 或使用 Node.js
npx http-server

# 访问 http://localhost:8000
```

## 🎯 使用方法

### 浏览提示词
1. 打开应用，查看所有提示词卡片
2. 使用顶部搜索框搜索关键词
3. 点击分类按钮筛选特定类别

### 复制提示词
1. 点击提示词卡片查看详情
2. 点击"📋 复制"按钮
3. 提示词已复制到剪贴板，可直接粘贴使用

### 点赞收藏
1. 点击"🤍 点赞"按钮标记喜欢的提示词
2. 点赞状态会保存在本地浏览器
3. 下次访问时自动恢复点赞状态

## 💡 提示词模板示例

### 专业文章撰写助手
```
你是一位专业的内容撰写专家。请帮我撰写一篇关于 [主题] 的文章。要求：
1. 文章长度约 [字数] 字
2. 包含引人入胜的标题
3. 清晰的段落结构
4. 使用具体案例和数据支持观点
5. 结尾提供可行的建议或总结
```

### 代码审查专家
```
你是一位资深的代码审查专家。请审查以下代码并提供改进建议。
从代码质量、性能优化、安全漏洞、最佳实践等方面进行评估。
```

## 🎨 界面设计

- **渐变背景** - 紫色到粉色的现代渐变
- **卡片布局** - 清晰的网格布局
- **悬停效果** - 平滑的卡片提升动画
- **模态框** - 优雅的弹出式详情展示
- **Toast 通知** - 操作反馈提示

## 🔧 自定义配置

### 添加新提示词

编辑 `index.html` 中的 `prompts` 数组：

```javascript
prompts: [
    {
        id: 13,
        category: '新分类',
        title: '提示词标题',
        description: '简短描述',
        content: '完整的提示词内容...',
        likes: 0,
        liked: false
    }
]
```

### 添加新分类

修改 `categories` 数组：

```javascript
categories: ['写作', '编程', '营销', '教育', '设计', '商业', '翻译', '创意', '新分类']
```

### 修改主题颜色

在 CSS 中修改渐变色：

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

## 📱 移动端支持

完全响应式设计，支持：
- 手机 (320px+)
- 平板 (768px+)
- 桌面 (1024px+)

## 🌐 浏览器兼容性

支持所有现代浏览器：
- ✅ Chrome 60+
- ✅ Firefox 57+
- ✅ Safari 11+
- ✅ Edge 79+

需要支持：
- Clipboard API
- LocalStorage
- ES6+ JavaScript

## 🎓 使用场景

- **内容创作者** - 快速找到写作灵感
- **程序员** - 获取代码审查和文档模板
- **营销人员** - 社交媒体和邮件营销模板
- **教育工作者** - 课程设计和学习计划
- **设计师** - UI/UX 评审指南
- **创业者** - 商业计划和创意头脑风暴

## 🚧 未来计划

- [ ] 用户账号系统
- [ ] 在线提交新提示词
- [ ] 提示词评分和评论
- [ ] 标签系统
- [ ] 高级搜索过滤
- [ ] 导出/导入提示词
- [ ] 多语言支持
- [ ] 暗黑模式
- [ ] 提示词版本历史
- [ ] AI 生成提示词建议

## 🤝 贡献

欢迎贡献！请随意：

1. Fork 这个仓库
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m '添加一些很棒的功能'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个 Pull Request

## 📄 许可证

MIT License - 可自由用于学习或商业用途。

## 🙏 致谢

- 设计灵感来自现代 SaaS 应用
- 使用 [Alpine.js](https://alpinejs.dev) 构建
- 图标使用 Emoji

## 📞 联系方式

- GitHub: [@rickyananda](https://github.com/rickyananda)
- Email: airdrophuntier96@gmail.com

## 🎮 立即开始

```bash
# 克隆
git clone https://github.com/rickyananda/prompt-library.git

# 打开
cd prompt-library
open index.html
```

开始探索最佳 AI 提示词！💡✨

---

**注意**: 这是一个前端演示项目。提示词数据存储在客户端。要实现真实的多用户平台，需要集成后端 API 和数据库。

## 🔗 相关链接

- [OpenAI Prompt Engineering](https://platform.openai.com/docs/guides/prompt-engineering)
- [Anthropic Prompt Library](https://docs.anthropic.com/claude/prompt-library)
- [PromptBase](https://promptbase.com/)
- [FlowGPT](https://flowgpt.com/)

## 💡 提示词编写技巧

### 1. 明确角色定位
```
你是一位 [专业角色]，擅长 [具体技能]...
```

### 2. 提供清晰的任务描述
```
请帮我 [具体任务]，要求：
1. [要求1]
2. [要求2]
3. [要求3]
```

### 3. 给出示例和上下文
```
背景：[项目背景]
目标：[想要达成的目标]
限制：[约束条件]
```

### 4. 指定输出格式
```
请以 [格式] 输出，包含：
- [元素1]
- [元素2]
- [元素3]
```

### 5. 迭代优化
根据 AI 的输出不断调整和优化提示词，直到获得满意的结果。

祝你使用愉快！🚀
