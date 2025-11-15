# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个Chrome浏览器扩展程序，专门为Google AI Studio提供论文分析提示词工具。该扩展通过内容脚本注入技术，与AI Studio网页交互，提供预定义的论文分析提示词和问题提取功能。

## 核心架构

### 文件结构
- `manifest.json`: Chrome扩展配置文件 (Manifest V3)
- `popup.html/css/js`: 扩展弹窗界面和逻辑
- `content.js`: 内容脚本，负责与AI Studio网页交互
- `images/`: 扩展图标资源

### 技术栈
- Chrome Extension API (Manifest V3)
- 原生JavaScript (ES6+)
- HTML5/CSS3
- Chrome Storage API

## 常用开发命令

### 扩展安装和测试
```bash
# 1. 在Chrome中启用开发者模式
# 2. 访问 chrome://extensions/
# 3. 点击"加载已解压的扩展程序"
# 4. 选择当前目录
```

### 测试环境
- 目标网站: https://aistudio.google.com/app/prompts/new_chat
- 测试账号: 需要Google账号登录AI Studio

## 核心功能实现

### 1. 提示词发送 (popup.js:45-75)
```javascript
// 核心发送逻辑
chrome.tabs.sendMessage({text: 'setPrompt', value: prompt});
```

### 2. 问题提取 (content.js:89-156)
- 多层级DOM遍历提取编号列表
- 支持有序列表(ol)、段落(p)、文本节点
- 智能编号识别和清理

### 3. 数据持久化
```javascript
// 使用Chrome Storage API
chrome.storage.local.set({questions: questions});
```

## 关键技术要点

### 内容脚本注入策略
- 动态检测和注入内容脚本
- 与网页DOM交互，查找输入框和按钮
- 支持多种按钮选择器策略

### DOM交互注意事项
- 高度依赖AI Studio的DOM结构
- 选择器可能因网站更新而失效
- 需要处理异步加载的内容

### 权限配置 (manifest.json:15-25)
- `activeTab`: 访问当前活动标签页
- `scripting`: 注入内容脚本
- `clipboardWrite`: 写入剪贴板
- `tabs`: 标签页操作
- `storage`: 本地存储

## 开发注意事项

### 选择器维护
- AI Studio网页结构变化会直接影响功能
- 定期检查和更新按钮选择器 (content.js:32-45)
- 建议添加选择器容错机制

### 中文内容处理
- 所有用户界面文本均为中文
- 提示词内容包含中英文混合
- 注意字符编码和文本处理

### 扩展发布流程
1. 更新manifest.json中的版本号
2. 测试所有核心功能
3. 提交代码并创建版本标签
4. 打包为zip文件上传到Chrome Web Store

## 常见问题排查

### 功能失效排查
1. 检查AI Studio网页DOM结构是否变化
2. 验证内容脚本是否正确注入
3. 检查Chrome扩展权限设置
4. 查看扩展后台错误日志

### 调试方法
```javascript
// 在popup.js中添加调试
console.log('Extension state:', extensionEnabled);
// 在content.js中添加调试
console.log('Found button:', button);
```

## 版本历史
- v8: 当前版本，包含完整的论文分析和问题提取功能
- v7: 问题提取功能优化
- v6: 基础功能实现

## 未来改进建议
1. 添加选择器自动检测和修复机制
2. 实现提示词配置化，支持自定义提示词
3. 添加用户设置和偏好存储
4. 增强错误处理和用户反馈
5. 添加单元测试覆盖