# 曹宇翔 · 作品集

**AI 应用 / Agent 开发 实习生** · 北京邮电大学 · 通信工程（大二在读）

📧 3752648239@qq.com ｜ 💻 [github.com/CX7799SR](https://github.com/CX7799SR) ｜ 📍 北京（可远程）｜ ⏰ 2027.01.18 – 03.14 可全职

---

## 项目精选

### 01 · [dsh-plugin-freemind](https://github.com/CX7799SR/dsh-plugin-freemind) — DeepSeek Harness 插件（2026.12）

把摘要、翻译、润色、改格式、出初稿这类「看一眼就能验收」的机械活，外包给 FreeMind 的免费模型链（0 积分、自动降级），主模型只做验收。

- 按 DeepSeek Harness 插件契约实现：`apply(ctx)` + `inject = ['tools']` + `ctx.tools.register(defineTool(...))`
- 注册 4 个工具：`freemind_ask` · `freemind_task`（33 个预设任务）· `freemind_health` · `freemind_stats`
- 复用已有开源 FreeMind 的 20+ Provider 自动降级链与缓存，不重复造轮子
- `fmPath` / `pythonPath` / `timeoutMs` 支持热配置；错误有明确中文提示
- 冒烟测试通过；真实调用 `polish` 0.5s 返回，标注「免费通道 bupt:qwen3.8-27b · 0 积分」

### 02 · [free-mind](https://github.com/CX7799SR/free-mind) — 零成本 AI 模型调度器（2025.11 – 2026.12）

- 4 个模块、3,100+ 行零依赖 Python：`fm.py` / `fm_gateway.py` / `fm_agent.py` / `bupt_gateway.py`
- 20+ Provider 自动降级：撞 429 自动切下一家、排队重试
- 33 个预设任务：摘要 / 翻译 / 润色 / JSON / CSV / 分类 / 正则 / 代码解释 / 校对 / LaTeX / 表格 / 大纲……
- 批量并行 + 长文本分块 + 本地缓存 + 调用留痕；无 Key 可跑 `selftest`

### 03 · 手写作业生成引擎（2026.11 – 2026.12）

- 字形贝塞尔轮廓 + 每字独立相位正弦场扰动 + even-odd 填充 + 3× 超采样抗锯齿
- 橡胶文学灵感体打底，补 72 个数学符号；公式解析、分式上下叠放、自动排版
- 跨 10+ 周课程作业稳定出稿

### 04 · ESP32-C3 遥控小车 PCB v2（2026.12）

- 初版「DRC 全绿但打样即死」→ 换 ESP32-C3-MINI-1 模组、补电源树、避开 strapping 引脚
- 输出设计说明、BOM、网表、引脚表；电气 DRC + 自写 `esp32c3_pincheck.py` 功能核查全通过

### 05 · 程序设计上机实验 4 连（C++）

- 文本模式匹配器（朴素 O(n·m)、忽略大小写、返回全部下标）
- 向量欧氏距离 + 1-NN 分类器
- 灰度图像阈值二值化
- 传感器数据采集：基类/派生类、堆上动态数组、深拷贝、排序统计

### 06 · 浏览器自动化 & AI 工作流

- 10+ 个 AI Skill 与自动化工作流；CDP + Playwright 批量文件上传与 EXIF 清理（50 个文件 20 分钟 → 2 分钟）
- MCP 协议封装 5 个常用工具；本地知识库 RAG 问答（可溯源片段）
- 系统研读 3 个开源 Agent 框架源码：ReAct 循环、记忆管理、工具注册、MCP 集成

---

## 技能矩阵

| 方向 | 内容 |
| --- | --- |
| 编程语言 | Python（熟练）· C / C++（熟悉） |
| AI / Agent | 大模型应用 · Prompt Engineering · Agent 工作流设计 · Tool Calling · MCP · ReAct · RAG |
| 工程工具 | CDP + Playwright · Git / GitHub · Linux 基础 · VS Code / Cursor · 嘉立创 EDA |
| 硬件 & 嵌入式 | ESP32 / STM32 · 原理图与 PCB 设计 · 电源树 / GPIO 分配 / DRC 核查 |

## 教育背景

**北京邮电大学 · 通信工程 · 本科（大二在读）** ｜ 2025.09 – 2029.06（预计）

核心课程：信号与系统、通信原理、数字信号处理、C 语言程序设计、数据结构、概率论与数理统计、高等数学、大学物理

## 关于我

通信工程本科在读，专注 AI 应用 / Agent 开发。习惯把重复、低效的事拆成可复用的工具：3,100+ 行的 FreeMind 开源调度器、dsh-plugin-freemind 插件、手写引擎、PCB 排错脚本、浏览器自动化，都是自己从痛点出发一路做完并验证。对 MCP 与 Agent 内部机制有源码级理解，具备从 Prompt 设计、工具调用到系统调试的端到端能力。寒假可全职投入（2027.01.18 – 03.14）。