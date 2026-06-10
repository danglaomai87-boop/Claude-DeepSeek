<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%2011-blue?style=flat-square&logo=windows" alt="Platform">
  <img src="https://img.shields.io/badge/Version-v1.0-green?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/Author-%E9%BA%A6%E9%93%AD%E4%B8%9A-orange?style=flat-square" alt="Author">
  <img src="https://img.shields.io/badge/Date-2026--06--10-lightgrey?style=flat-square" alt="Date">
</p>

# 🚀 Claude Code + DeepSeek V4 Pro 部署指南

> 无需 Anthropic 付费账号，使用 DeepSeek V4 Pro 驱动 Claude Code，Windows 11 一站式部署。

---

## 📖 目录

- [前置组件](#-前置组件)
- [部署流程图](#-部署流程图)
- [详细步骤](#-详细步骤)
  - [1. 安装 Node.js](#1-安装-nodejs)
  - [2. 安装 Claude Code](#2-安装-claude-code)
  - [3. 安装 GIT](#3-安装-git)
  - [4. 绕过登录验证](#4-绕过登录验证)
  - [5. 安装 CC-Switch](#5-安装-cc-switch)
  - [6. 配置 DeepSeek API Key](#6-配置-deepseek-api-key)
  - [7. 启动并切换模型](#7-启动并切换模型)
  - [8. VS Code 可视化](#8-vs-code-可视化)
- [验证清单](#-验证清单)
- [常见问题](#-常见问题)
- [作者 & 许可](#-作者--许可)

---

## 📦 前置组件

| 组件 | 用途 | 必装 |
|------|------|:---:|
| **Node.js** | Claude Code 运行时环境 | ✅ |
| **GIT** | Windows 11 默认未安装，缺失会导致 Claude Code 无法启动 | ✅ |
| **CC-Switch** | 绕过 Anthropic 登录，一键切换底层大模型 | ✅ |
| **VS Code** | 免费编辑器，安装后 90% 操作可用鼠标完成 | 👍 推荐 |

---

## 🔄 部署流程图

```mermaid
flowchart TD
    A["1. 安装 Node.js"] --> B["2. 安装 Claude Code"]
    B --> C["3. 安装 GIT"]
    C --> D["4. 修改配置文件"]
    D --> E["5. 安装 CC-Switch"]
    E --> F["6. 获取 DeepSeek API Key"]
    F --> G["7. 配置 API 并启动"]
    G --> H["8. 安装 VS Code 插件"]
    H --> I["✅ 部署完成"]

    style A fill:#e1f5fe,stroke:#0288d1
    style B fill:#e1f5fe,stroke:#0288d1
    style C fill:#e1f5fe,stroke:#0288d1
    style D fill:#fff3e0,stroke:#f57c00
    style E fill:#e8f5e9,stroke:#388e3c
    style F fill:#fce4ec,stroke:#c62828
    style G fill:#e8f5e9,stroke:#388e3c
    style H fill:#e1f5fe,stroke:#0288d1
    style I fill:#c8e6c9,stroke:#2e7d32
```

---

## 📝 详细步骤

### 1. 安装 Node.js

| 项目 | 内容 |
|------|------|
| **下载** | [https://nodejs.org/en/download](https://nodejs.org/en/download) |
| **安装** | 下载安装包，一路点击"下一步" |
| **验证** | `Win+R` → 输入 `cmd` → 输入 `node -v`，显示版本号即成功 |

![Node.js 验证界面](images/image1.png)

---

### 2. 安装 Claude Code

| 项目 | 内容 |
|------|------|
| **环境** | PowerShell（**以管理员身份运行**） |
| **安装** | `npm install -g @anthropic-ai/claude-code` |
| **验证** | `claude --version`，显示版本号（如 `2.1.37`）即成功 |

---

### 3. 安装 GIT

| 项目 | 内容 |
|------|------|
| **下载** | [https://git-scm.com/install/windows](https://git-scm.com/install/windows) |
| **安装** | 下载安装包，一路点击"下一步" |
| **⚠️ 重要** | Windows 11 默认未安装 GIT，缺失会导致 Claude Code 无法运行 |

![GIT 安装](images/image2.png)

> [!WARNING]
> 安装 GIT 后，**必须重新打开 PowerShell**，否则环境变量不生效。

---

### 4. 绕过登录验证

这是**最关键的一步**——跳过 Anthropic 账号强制登录。

| 项目 | 内容 |
|------|------|
| **文件位置** | 用户目录下的 `claude.json` |
| **推荐工具** | Notepad++ |
| **操作方法** | 在最后一行大括号前，加英文逗号 `,`，回车换行后输入 `"hasCompletedOnboarding": true` |

<details>
<summary>📝 点击查看 JSON 修改前后对比</summary>

**修改前：**
```json
{
  "key1": "value1",
  "key2": "value2"
}
```

**修改后：**
```json
{
  "key1": "value1",
  "key2": "value2",
  "hasCompletedOnboarding": true
}
```

> 注意：倒数第二行末尾的英文逗号 `,` 不能漏！

</details>

---

### 5. 安装 CC-Switch

| 项目 | 内容 |
|------|------|
| **下载** | [https://github.com/farion1231/cc-switch/releases](https://github.com/farion1231/cc-switch/releases) |
| **用途** | 一键切换 Claude Code 底层大模型，支持接入 DeepSeek / 自定义 API |

![CC-Switch 下载页面](images/image3.png)

---

### 6. 配置 DeepSeek API Key

| 步骤 | 操作 |
|:--:|------|
| ① | 打开 [DeepSeek 官网](https://platform.deepseek.com)，注册 / 登录 |
| ② | 充值任意金额（API 按量计费，费用极低） |
| ③ | 左侧菜单点击 **API keys** → 点击 **创建 API key** |
| ④ | 复制生成的 Key 字符串，妥善保存 |

![DeepSeek API 配置](images/image4.png)

---

### 7. 启动并切换模型

#### 步骤 A：将 API Key 绑定到 CC-Switch

打开 CC-Switch → **添加供应商** → 选择 **DeepSeek** → 粘贴 API Key。

![CC-Switch 添加 DeepSeek](images/image5.png)

#### 步骤 B：启动 Claude Code

PowerShell（管理员）中输入 `claude`，应直接进入（无需登录）。

#### 步骤 C：切换模型

在 Claude Code 对话中输入 `/model` → 选择 **DeepSeek V4 Pro** → 回车。

> [!TIP]
> 输入 **"你当前是什么模型"** 验证，若回答 DeepSeek V4 Pro，说明切换成功。

---

### 8. VS Code 可视化

安装 VS Code 后，90% 的操作可通过鼠标完成，体验接近 ChatGPT 网页版。

| # | 操作 | 截图 |
|:--:|------|:---:|
| ① | 插件市场搜索 **"简体"**，安装中文语言包 | — |
| ② | 插件市场搜索 **Claude Code**，安装 | ![安装插件](images/image6.png) |
| ③ | 安装后右上角出现 Claude Code 图标 | ![图标位置](images/image7.png) |
| ④ | 点击图标 → 可视化对话 | — |
| ⑤ | 也可在 VS Code 内置终端使用 | ![终端模式](images/image8.png) |

---

## ✅ 验证清单

部署完成后，逐项确认：

- [ ] `node -v` 正常输出版本号
- [ ] `claude --version` 正常输出版本号
- [ ] `git --version` 正常输出版本号
- [ ] `claude.json` 已添加 `"hasCompletedOnboarding": true`
- [ ] CC-Switch 已配置 DeepSeek API Key
- [ ] PowerShell 中 `claude` 可直接启动（无需登录）
- [ ] `/model` 可切换到 DeepSeek V4 Pro
- [ ] 询问"你当前是什么模型"返回正确
- [ ] VS Code 右上角 Claude Code 图标可见

---

## 🛠 常见问题

<details>
<summary><b>❌ claude 命令无法识别</b></summary>

Node.js 未安装或环境变量未生效 → 重新安装 Node.js，重启 PowerShell。
</details>

<details>
<summary><b>❌ Claude Code 启动报错</b></summary>

GIT 未安装 → 安装 GIT 后重新打开 PowerShell。
</details>

<details>
<summary><b>❌ 提示需要登录 Anthropic 账号</b></summary>

`claude.json` 修改不正确 → 检查：
1. 倒数第二行末尾是否加了英文逗号 `,`
2. 引号是否为英文半角 `"`（不是中文全角 `"`
</details>

<details>
<summary><b>❌ /model 命令无 DeepSeek 选项</b></summary>

CC-Switch 未正确配置 → 打开 CC-Switch，检查 DeepSeek 供应商是否已添加且 API Key 正确。
</details>

<details>
<summary><b>❌ DeepSeek 调用返回错误</b></summary>

余额不足或 Key 失效 → 登录 [DeepSeek 平台](https://platform.deepseek.com) 检查余额和 Key 状态。
</details>

<details>
<summary><b>❌ VS Code 无 Claude Code 图标</b></summary>

插件未安装 → 在插件市场搜索 `Claude Code`，安装官方插件。
</details>

---

## 👤 作者 & 许可

| | |
|------|------|
| **文档名称** | Claude Code + DeepSeek V4 Pro 部署指南 |
| **作者** | **麦铭业** |
| **版本** | v1.0 |
| **日期** | 2026-06-10 |
| **许可** | 本文档仅供内部使用，保留所有权利 |

---

### 📌 署名保护建议

> 提交给领导或团队时，以下方法可确保作者身份不被丢失：

| 方法 | 操作 | 推荐场景 |
|------|------|:---:|
| **文件属性** | 右键文件 → 属性 → 详细信息 → 作者填入"麦铭业" | 电子存档 |
| **页眉页脚** | 页眉：`作者：麦铭业`，页脚：`© 麦铭业` | 打印分发 |
| **文件名** | 命名为 `部署指南_麦铭业_v1.0.md` | 邮件/IM 发送 |
| **文档内部** | 开篇 + 结尾标注作者（本文已采用 ✅） | 任意场景 |

> [!IMPORTANT]
> 提交前建议导出为 **PDF**，PDF 中的作者元数据比 Markdown/Word 更难被篡改或遗漏。

---

<p align="center">
  <sub>Made with ❤️ by <b>麦铭业</b> | 2026</sub>
</p>
