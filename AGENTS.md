# Repository Guidelines

## 项目结构与模块组织
AI Studio Helper Chrome 扩展采用扁平布局，所有运行时代码置于仓库根目录以便 Chrome “Load unpacked”。`manifest.json` 声明扩展权限与入口；`content.js` 负责向 https://aistudio.google.com/* 注入逻辑并执行 prompt 写入与问题抽取；`popup.html`、`popup.css`、`popup.js` 构成弹窗 UI 与按钮事件；`images/` 存储 16/48/128px 图标；`README.md` 解释用途。新增文件时遵循“注入逻辑在 content.js，界面逻辑在 popup.*，静态资产进 images/”的划分，避免创建多级目录导致加载失败。

## 构建、测试与开发命令
- `zip -r dist.zip manifest.json popup.html popup.css popup.js content.js images`：打包可分发的 zip，供 Chrome Web Store 或手动安装。
- `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --disable-extensions-file-access-check --load-extension="$(pwd)"`：在 macOS 命令行直接以开发者模式加载当前目录，复现运行环境。
- `npm install`（可选）：若需引入 lint 工具，可先初始化 package.json，再添加需要的 devDependencies；保持根目录无冗余脚本。

## 编码风格与命名约定
项目使用原生 ES6，无打包器；保持 2 空格缩进、单引号、必需语句分号、驼峰命名函数与变量。事件名、消息 action（如 `insertPrompt`、`extractQuestions`）必须与 popup 与 content 两端一致。DOM 查询尽量使用语义性选择器，避免硬编码深层路径。

## 测试指南
当前无自动化测试，提交前需在 https://aistudio.google.com/app/prompts/new_chat 上执行手测：1) 加载扩展；2) 点击两个按钮确认 prompt 注入与 Run 按钮自动触发；3) 在已有回答的会话中运行问题抽取，控制台应打印提取日志并返回至少 5 个问题节点；4) 观察异常提示是否为中文。引入新功能时，请补充最小复现步骤到 PR 描述。

## 提交与 PR 规范
历史提交（`git log` 可见 `v4`~`v8`）偏向短标签式描述。继续沿用“版本号或功能名+一句状态”的模式，如 `prompt-flow-fallback`。PR 描述需包含：变更概述、影响页面、手测结果（含截图或录屏链接）、关联 Issue。若改动 manifest 权限或 host 列表，必须在 PR 中另起段落解释原因及安全影响，并提示审核者在 Chrome 中重新授权。

## 安全与配置提示
扩展未存储凭证，所有 prompt 文本写在 popup 层，严禁将用户私有密钥硬编码到脚本。新增权限前先确认是否能通过既有 `activeTab`/`scripting` 实现；如必须增加，请更新 AGENTS.md 并在 README 明示。提交 zip 包前删除本地调试日志或多余资源，确保压缩包仅含运行所需文件。
