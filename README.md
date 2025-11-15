# Linus Paper Chrome Studio - AI Studio 论文分析助手

一款专为 Google AI Studio 设计的 Chrome 浏览器扩展，提供专业的论文分析提示词和智能问题提取功能，帮助研究者更高效地进行学术论文分析。

![Version](https://img.shields.io/badge/version-1.0-blue.svg)
![Chrome](https://img.shields.io/badge/platform-Chrome-yellow.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## ✨ 核心功能

### 🎯 专用提示词系统
- **论文综合分析**：提供深度论文分析框架，涵盖研究背景、方法论、创新点、实验结果等全方位维度
- **关键问题生成**：自动生成10个核心研究问题，帮助快速把握论文要点和批判性思考

### 🤖 智能交互体验
- **无缝集成**：与 Google AI Studio 完美融合，操作流畅自然
- **一键注入**：点击即可将专业提示词注入到 AI Studio 对话界面
- **自动执行**：提示词注入后自动触发运行，无需额外操作

### 📋 问题提取引擎
- **智能识别**：从 AI Studio 对话历史中精准提取编号列表和关键问题
- **多层级解析**：支持有序列表、段落、文本节点的深度遍历
- **智能清理**：自动清理和规范化问题文本格式

## 🚀 快速开始

### 安装方式

#### 方式一：开发者模式安装（推荐）
1. 克隆或下载本项目到本地
2. 打开 Chrome 浏览器，访问 `chrome://extensions/`
3. 开启右上角的「开发者模式」
4. 点击「加载已解压的扩展程序」
5. 选择项目文件夹
6. 扩展图标将出现在浏览器工具栏中

#### 方式二：命令行加载（macOS）
```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --disable-extensions-file-access-check \
  --load-extension="$(pwd)"
```

### 使用指南

1. **访问目标网站**：打开 [Google AI Studio](https://aistudio.google.com/app/prompts/new_chat)
2. **启动扩展**：点击浏览器工具栏中的扩展图标
3. **选择功能**：
   - 点击「论文分析」按钮进行深度论文分析
   - 点击「关键问题」按钮生成研究问题
4. **自动执行**：提示词将自动注入并运行

## 🏗️ 技术架构

### 核心技术栈
- **Chrome Extension API (Manifest V3)**：采用最新的扩展程序规范
- **原生 JavaScript (ES6+)**：轻量级实现，无外部依赖
- **HTML5/CSS3**：现代化的用户界面设计
- **Chrome Storage API**：数据持久化和用户偏好存储

### 文件结构
```
linus_paper_chrome_studio/
├── manifest.json          # 扩展配置文件（Manifest V3）
├── popup.html            # 扩展弹窗界面
├── popup.css             # 弹窗样式文件
├── popup.js              # 弹窗逻辑和事件处理
├── content.js            # 内容脚本，与AI Studio网页交互
├── images/               # 扩展图标资源
│   ├── icon16.png        # 16x16 图标
│   ├── icon48.png        # 48x48 图标
│   └── icon128.png       # 128x128 图标
├── README.md             # 项目文档
├── CLAUDE.md             # 开发指南
└── AGENTS.md             # 代码规范
```

### 权限说明
- `activeTab`：访问当前活动标签页
- `scripting`：注入内容脚本到目标页面
- `clipboardWrite`：写入剪贴板权限
- `tabs`：标签页操作权限
- `storage`：本地数据存储权限

## 🔧 开发指南

### 本地开发
```bash
# 克隆项目
git clone https://github.com/sevenyearsonelife/linus_paper_chrome_studio.git
cd linus_paper_chrome_studio

# 加载到Chrome（开发者模式）
# 1. 打开 chrome://extensions/
# 2. 启用开发者模式
# 3. 点击"加载已解压的扩展程序"
# 4. 选择当前目录
```

### 构建发布包
```bash
# 创建发布包
zip -r dist.zip manifest.json popup.html popup.css popup.js content.js images/
```

### 代码规范
- 使用 2 空格缩进
- 采用单引号字符串
- 必需语句添加分号
- 函数和变量使用驼峰命名法
- 事件名和消息动作保持一致性

### 调试技巧
```javascript
// 在 popup.js 中调试
console.log('Extension state:', extensionEnabled);

// 在 content.js 中调试
console.log('Found button:', button);
console.log('DOM structure updated');
```

## ⚠️ 重要说明

### 兼容性要求
- **Chrome 版本**：建议使用 Chrome 88+ 以支持 Manifest V3
- **目标网站**：仅支持 Google AI Studio (https://aistudio.google.com/*)
- **网络环境**：需要能够正常访问 Google 服务

### 使用限制
- 本扩展专为 Google AI Studio 设计，不保证在其他网站的兼容性
- 功能依赖于 AI Studio 的 DOM 结构，网站更新可能影响功能正常使用
- 不存储用户任何敏感信息或对话内容

### 更新维护
- 定期检查 AI Studio 网站结构变化
- 及时更新 DOM 选择器以适应网站改版
- 关注 Chrome Extension API 的更新和变更

## 🐛 问题排查

### 常见问题

**Q: 扩展图标未显示在工具栏中**
A: 检查是否正确启用开发者模式并加载了扩展程序

**Q: 点击按钮无反应**
A:
1. 确认当前页面为 Google AI Studio
2. 检查浏览器控制台是否有错误信息
3. 尝试刷新页面重新加载扩展

**Q: 提示词注入失败**
A:
1. 检查 AI Studio 页面是否完全加载
2. 验证内容脚本是否正确注入
3. 查看扩展权限设置是否正确

### 调试步骤
1. 打开 Chrome 扩展管理页面
2. 找到本扩展，点击「检查视图」
3. 查看弹窗和内容脚本的错误日志
4. 在 AI Studio 页面按 F12 打开开发者工具查看控制台

## 📈 版本历史

- **v1.0 (当前版本)**：完整的论文分析和问题提取功能
  - 实现论文综合分析提示词
  - 添加关键问题自动生成
  - 智能问题提取和格式化
  - 优化用户界面和交互体验

## 🤝 贡献指南

我们欢迎社区贡献！请遵循以下步骤：

1. Fork 本项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

### 开发建议
- 新功能请添加相应的测试用例
- 保持代码风格与现有代码一致
- 更新相关文档说明
- 确保 Chrome Web Store 审核政策合规

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🔗 相关链接

- [Google AI Studio](https://aistudio.google.com/)
- [Chrome Extension 开发文档](https://developer.chrome.com/docs/extensions/)
- [Manifest V3 指南](https://developer.chrome.com/docs/extensions/mv3/)

## 📞 联系方式

如有问题或建议，请通过以下方式联系：
- 创建 GitHub Issue
- 发送邮件至项目维护者

---

**⚡ 让论文分析更高效，让 AI 研究更智能！**