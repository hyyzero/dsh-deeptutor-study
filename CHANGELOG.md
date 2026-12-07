# Changelog

## 0.1.5

- 修复：准备学习环境成功后，重启 DSH 面板又显示「未就绪」。两处就绪探测都依赖了不该依赖的东西——Python 路径只从 `DEEPTUTOR_LOCAL_BIN` 环境变量取（重启后进程可能拿不到），主目录只认 `knowledge_bases/kb_config.json`（新装还没有知识库时该文件不存在）。改为按插件内的 `runtime/venv`、`runtime/home.txt` 定位，主目录用 `data/user/settings/model_catalog.json` 判断
- 修复：`resolveHome` 在 `runtime/home.txt` 缺失时回退到插件自带的 `deeptutor-home`

## 0.1.4

- 修复：「准备学习环境」原来只装 deeptutor 本体，讲解/研究/笔记本/记忆四个模块缺失且升级后会掉启用状态。现在安装 solve、research、memory、notebook，并逐个启用 core/knowledge/parsing/questions/visualize/mastery/books 等模块，装完即为 ready
- 改进：优先用 uv 安装依赖（没有 uv 才回退 pip）。pip 解析 deeptutor 依赖时会长时间回查，实测卡住十分钟以上；uv 两分钟内装完
- 依赖版本对齐到 1.7.5（deeptutor 与 books 同版本，避免模块版本错配导致 ready=false）
- 修复：带 `[CmdletBinding()]` 的脚本里，`$PSScriptRoot` 在 `param()` 默认值中是空字符串，导致「准备学习环境」报 `Split-Path : Cannot bind argument to parameter Path because it is an empty string`。改为在脚本正文里解析插件根目录，并对 `$MyInvocation.MyCommand.Path` 兜底（`scripts/setup.ps1`、`scripts/install-skills.ps1`）
## 0.1.3

- 侧栏三个入口（错题本 / 知识库管理 / 温习）合并成一个「学习」入口，页面顶部用三张卡片切换

- 修复：Windows PowerShell 5.1 按 ANSI 读取脚本导致 setup.ps1 解析失败（三个 .ps1 改为 UTF-8 with BOM）
- 修复：准备学习环境后宿主仍找不到 DeepTutor 主目录；setup 现在写入 runtime/home.txt，并持久化 DEEPTUTOR_HOME
- 修复：主目录尚未建立时，知识库页面报 ENOENT；列目录前会先建目录并容错

## 0.1.2

- 新增「选段提问」：选中回复里的一段文字，浮条上出现「我有疑问」
- 支持攒多条批注后一次性发送，按编号拼成一条消息；也可开旁路会话单独回答，答案显示在浮动卡片里，关闭即归档
- 「功能」面板新增作用范围选择器：仅学习模式 / 所有会话；读不到当前预设时按所有会话处理，条目显示为「未识别」
- 高亮走 CSS Custom Highlight，并记录同一段文字是第几次出现，重渲染后仍能还原到原来那句
- 浮窗答案按 Markdown 渲染，回复里的 `dsh-ui` 卡片折叠为一行提示
- 浮条按压改用坐标判定，避开全屏覆盖层吞掉 click；面板与各节补错误边界，单节出错不再带走按钮
- 浏览器专属代码在 Node 环境下直接跳过，仓库自带探针恢复通过

## 0.1.1

- 新增侧栏页「温习」：选一个知识库，按「讲解 → 出题 → 判分」的节奏复习，错题自动进错题本
- 知识库管理支持创建空库（仅登记文件夹，稍后再放文档）与索引
- 知识库管理新增文件夹选择、文件夹统计、删除到回收站与恢复
- 新增「总结入库」：读取最近的会话，生成摘要写入知识库（`scripts/digest.py` + 技能 `kb-digest`）
- 新增输入框右侧「功能」面板：汇总开关与状态
- 环境准备增加向量服务端口探测与自动拉起
- 会话读取工具 `scripts/session-tool.py`
- 附带 `install.ps1`：装包、复制技能、写环境变量

## 0.1.0

首个可用版本。

- 学习模式预设 `study`：标准模式的超集，额外挂载 `deeptutor_*` 工具，并带交互协议
- 左侧栏「错题本」：判分后自动收录、按知识点分组、页内答题与本地判分、间隔复习
- 左侧栏「知识库管理」：列表 / 新建 / 改名 / 删除 / 设为默认 / 文档预览 / 外部打开
- 环境准备：页面上的「准备学习环境」按钮，调用 `scripts/setup.ps1` 建 venv、装依赖、写配置、拉模型、起 embedding 服务
- 运行时指针：启动时把 `pluginRoot` / `python` / `bookctl` / `vizTemplate` 写进工作区 `.dsh-study/env.json`
- 书籍生成：`scripts/bookctl.py` 封装 `BookEngine`，五步流水线（create → spine → reorder → compile → export）
- 画图模板：`scripts/viz-template.html`，含脚本被禁时的静态兜底

已知限制：

- 仅 Windows（`explorer.exe`、PowerShell 安装脚本、盘符路径）
- 依赖已有 DeepSeek 凭据；embedding 必须本地跑模型（DeepSeek 无 embedding 接口）
- GenUI 为可选依赖，缺失时出题降级为 `ask_user_question`
