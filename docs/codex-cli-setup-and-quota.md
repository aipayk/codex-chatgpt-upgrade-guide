# OpenAI Codex CLI / IDE 扩展安装配置、账号登录与额度排查实战教程

针对日常使用终端和本地编辑器的程序员，梳理 **OpenAI Codex CLI** 与 **IDE 扩展** 的完整环境准备、ChatGPT 订阅授权登录流程以及常见额度超限排查方法。

---

## 一、安装前环境要求

- **Node.js**：建议 **Node.js 20 LTS** 或更高版本；
- **系统支持**：macOS、Linux（Ubuntu / Debian 等）或 Windows（推荐在 **WSL2** 环境下运行，路径兼容性与终端权限表现更稳定）；
- **账号前提**：拥有有效的 ChatGPT 账号，且已开通 **ChatGPT Plus** 或 **Pro（5X / 20X）** 订阅权限（或账号内持有可用的 Codex Credits 额度）。

---

## 二、快速安装与账号登录步骤

### 1. 全局安装 Codex CLI
```bash
npm install -g @openai/codex
```
安装完成后检查版本确认成功：
```bash
codex --version
```

### 2. 使用 ChatGPT 订阅账号登录授权（OAuth）
在你的项目根目录下直接启动：
```bash
codex
```
首次运行时会引导你选择认证方式，选择 **Sign in with ChatGPT** 后：
1. 终端会打开浏览器跳转至官方 OAuth 授权页；
2. 使用你已经升级好 Plus / Pro 订阅的 ChatGPT 账号完成登录授权；
3. 授权成功后终端自动接管本地工作目录，即可开始多文件读写、生成单元测试与执行重构任务。

> **小提示**：如果你是刚给原账号充完会员或兑换完 Codex 补充点数，建议先在网页端确认 `Settings -> Subscription` 已显示最新套餐，再在终端执行退出重登，让本地认证凭证刷新为最新额度状态。

---

## 三、日常高频排查：额度报错与卡顿原因

### 1. 提示达到当前周期额度上限（Rate / Usage Limit Reached）
- **原因**：Codex CLI 在连续读取大仓库目录（如未过滤 `node_modules`、`dist`、日志目录）时，单轮上下文消耗非常快，短时间内高频多文件循环容易触达 Plus 档位的周期保护阈值。
- **优化习惯**：
  1. 在仓库根目录配置清晰的忽略规则与项目说明文件（`AGENTS.md`），提前约束 Codex 优先关注核心目录、避免全仓盲扫；
  2. 复杂大任务拆分成“先定位排查 → 确认方案 → 分模块改写”，减少单次反复全量重试；
  3. 当遇到阶段性赶项目、Plus 周期额度不够用时，直接按需补充 **Codex 点数**（参考 [`https://shop.aipayk.com/item/510`](https://shop.aipayk.com/item/510)）；如果是全天候高频多项目并行，建议直接评估升级 **ChatGPT 5X（$100 档）**（[`https://shop.aipayk.com/item/267`](https://shop.aipayk.com/item/267)）。

### 2. IDE 扩展（VS Code / Cursor 等）与终端额度是共享的吗？
- **是的**：只要登录在同一个 ChatGPT 账号下，你的网页端任务、IDE 扩展与终端 Codex CLI 会共享对应的订阅权限池或账户补充点数，无需重复在不同客户端单独付费购买会员。

### 3. 刚续费/刚升级仍显示旧免费版状态怎么办？
1. 在浏览器打开 ChatGPT 网页端并完全刷新，确认左下角已变更为 `Plus` 或 `Pro`；
2. 在本地终端清除或刷新当前 Codex 登录会话后重新发起一次 OAuth 登录即可同步。
