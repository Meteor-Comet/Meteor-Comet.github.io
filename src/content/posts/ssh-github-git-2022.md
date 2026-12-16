---
title: 如何使用SSH连接GitHub和本地以方便git操作
published: 2022-06-10
updated: 2026-12-16
description: Windows（PowerShell / Git Bash）为主、兼顾 macOS 与 Linux 的 GitHub SSH 密钥配置完整指南，涵盖 Ed25519、ssh-agent 持久化、多账号隔离、443 端口与代理穿透、SSH 提交签名及故障排查。
image: /images/ssh-github-git-2022.jpg
category: DevOps与工具
tags:
  - Git
  - SSH
  - Windows
  - GitHub
draft: false
---

<details open class="in-post-toc-card border border-neutral-200/80 dark:border-neutral-700/80 rounded-xl p-4 my-4 bg-neutral-50/50 dark:bg-neutral-800/30">
<summary class="font-bold text-base cursor-pointer select-none text-neutral-800 dark:text-neutral-200 flex items-center justify-between outline-none">
📑 本文目录（点击收起 / 展开）
</summary>

<div class="max-h-72 overflow-y-auto mt-3 pt-2 border-t border-neutral-200/60 dark:border-neutral-700/60 hide-scrollbar">

## 目录

- [前言与工作流总览](#前言与工作流总览)
- [1. SSH 密钥基础知识与算法选型](#1-ssh-密钥基础知识与算法选型)
  - [1.1 为什么推荐用 SSH 替代 HTTPS](#11-为什么推荐用-ssh-替代-https)
  - [1.2 非对称加密认证原理](#12-非对称加密认证原理)
  - [1.3 密钥算法选型：Ed25519 vs RSA](#13-密钥算法选型ed25519-vs-rsa)
- [2. 环境准备：理清 Windows 下的两套 OpenSSH](#2-环境准备理清-windows-下的两套-openssh)
  - [2.1 Windows 原生 OpenSSH 与 Git Bash 自带 SSH 的区别](#21-windows-原生-openssh-与-git-bash-自带-ssh-的区别)
  - [2.2 检查环境与已有密钥](#22-检查环境与已有密钥)
- [3. 生成 SSH 密钥对并托管到 ssh-agent](#3-生成-ssh-密钥对并托管到-ssh-agent)
  - [3.1 生成 Ed25519 密钥对](#31-生成-ed25519-密钥对)
  - [3.2 启动并持久化 ssh-agent](#32-启动并持久化-ssh-agent)
  - [3.3 将私钥添加到 ssh-agent](#33-将私钥添加到-ssh-agent)
- [4. 将公钥添加到 GitHub 并测试连通性](#4-将公钥添加到-github-并测试连通性)
  - [4.1 一键复制公钥内容](#41-一键复制公钥内容)
  - [4.2 在 GitHub 中添加 SSH Key](#42-在-github-中添加-ssh-key)
  - [4.3 测试 SSH 连接与核对主机指纹](#43-测试-ssh-连接与核对主机指纹)
- [5. 配置 ~/.ssh/config 与多账号管理](#5-配置-sshconfig-与多账号管理)
  - [5.1 创建与编辑配置文件](#51-创建与编辑配置文件)
  - [5.2 单账号标准配置](#52-单账号标准配置)
  - [5.3 多账号与多平台管理（GitHub / GitLab / Gitee）](#53-多账号与多平台管理github--gitlab--gitee)
  - [5.4 配合 Git includeIf 按目录自动切换身份](#54-配合-git-includeif-按目录自动切换身份)
- [6. 配置 Git 使用 SSH](#6-配置-git-使用-ssh)
  - [6.1 统一 Windows Git 的 SSH 客户端（重要）](#61-统一-windows-git-的-ssh-客户端重要)
  - [6.2 配置 Git 用户信息](#62-配置-git-用户信息)
  - [6.3 使用 SSH 克隆仓库或迁移现有 HTTPS 仓库](#63-使用-ssh-克隆仓库或迁移现有-https-仓库)
- [7. 网络优化：443 端口与代理穿透](#7-网络优化443-端口与代理穿透)
  - [7.1 方案一：走 443 端口绕过 22 端口封锁](#71-方案一走-443-端口绕过-22-端口封锁)
  - [7.2 方案二：通过 ProxyCommand 走本地代理](#72-方案二通过-proxycommand-走本地代理)
- [8. 进阶安全与效率技巧](#8-进阶安全与效率技巧)
  - [8.1 使用 SSH 密钥对 Git Commit 签名（Verified 徽章）](#81-使用-ssh-密钥对-git-commit-签名verified-徽章)
  - [8.2 服务器 / CI 使用 Deploy Keys](#82-服务器--ci-使用-deploy-keys)
  - [8.3 WSL2 与 Windows 共享 SSH 密钥](#83-wsl2-与-windows-共享-ssh-密钥)
  - [8.4 VS Code / JetBrains / TortoiseGit 集成要点](#84-vs-code--jetbrains--tortoisegit-集成要点)
- [9. 常见问题与故障排查](#9-常见问题与故障排查)
  - [9.1 私钥权限过高：Permissions are too open](#91-私钥权限过高permissions-are-too-open)
  - [9.2 找不到认证代理：Could not open a connection to your authentication agent](#92-找不到认证代理could-not-open-a-connection-to-your-authentication-agent)
  - [9.3 连接超时：port 22: Connection timed out](#93-连接超时port-22-connection-timed-out)
  - [9.4 认证被拒：Permission denied (publickey)](#94-认证被拒permission-denied-publickey)
  - [9.5 主机指纹异常：Host key verification failed](#95-主机指纹异常host-key-verification-failed)
- [10. 总结与速查清单](#10-总结与速查清单)

</div>
</details>

## 前言与工作流总览

GitHub 自 2021 年起已全面停止对 Git HTTPS 操作的账号密码认证，改用 Personal Access Token (PAT) 或 SSH 密钥。相比每次都需要管理过期时间的 Token，**SSH 密钥**一次配置即可长期免密推拉代码，且天然支持多账号隔离、代理穿透与 Commit 签名。

本文以 **Windows 10 / 11（PowerShell 与 Git Bash）** 为主线，同时覆盖 **macOS 与 Linux** 平台差异，带你完成从零配置到进阶排错的全流程。

```mermaid
graph LR
    subgraph 本地开发环境 Local Machine
        Work[工作区 Working Dir] -->|git add| Index[暂存区 Staging]
        Index -->|git commit -S| LocalRepo[本地仓库 Local Repo]
        LocalRepo -->|Git 调用 SSH| Agent[ssh-agent 密钥代理]
        Agent -->|读取配置| Config[~/.ssh/config]
        Config -->|匹配私钥| Key[id_ed25519 私钥]
    end
    subgraph 远程服务端 Remote Server
        Key -->|Port 22 / 443 / Proxy| GitHub[GitHub 远程仓库]
    end
```

---

## 1. SSH 密钥基础知识与算法选型

### 1.1 为什么推荐用 SSH 替代 HTTPS

| 对比维度 | SSH 协议 (`git@github.com:...`) | HTTPS 协议 (`https://github.com/...`) |
| :--- | :--- | :--- |
| **认证方式** | 非对称密钥对（私钥本地保管，公钥上传 GitHub） | Personal Access Token (PAT) 或浏览器 OAuth 凭证 |
| **免密体验** | 配合 `ssh-agent` 后完全无感 | 依赖 Git Credential Manager 缓存，Token 过期需重新生成 |
| **多账号切换** | 通过 `~/.ssh/config` 绑定不同别名，切换极其清晰 | 多账号切换易发生凭证缓存串号 |
| **网络兼容性** | 默认走 22 端口（受限网络可切 443 端口或走代理） | 默认走 443 端口，易受代理工具配置影响 |

### 1.2 非对称加密认证原理

SSH 认证基于非对称加密：
- **公钥（`*.pub`）**：可公开分享，上传至 GitHub 账户设置中。
- **私钥（无 `.pub` 后缀）**：**绝对保密**，仅保存在本地 `~/.ssh/` 目录中。
- 当执行 `git push` 或 `git pull` 时，GitHub 使用你上传的公钥发起挑战（Challenge），本地客户端使用对应私钥签名响应，验证通过即建立安全加密通道，全程无需在网络上传输私钥或密码。

### 1.3 密钥算法选型：Ed25519 vs RSA

:::tip[推荐选择 Ed25519]
GitHub 官方明确推荐优先使用 **Ed25519** 算法。相比传统的 RSA 4096：
- **安全性更高**：基于椭圆曲线签名，抗侧信道攻击能力更强。
- **性能更好、体积更小**：公钥仅几十字节，生成与握手速度极快。
- 仅在必须兼容极老旧的操作系统或不支持 Ed25519 的内网 Git 服务时，才退而使用 `RSA 4096`。
:::

---

## 2. 环境准备：理清 Windows 下的两套 OpenSSH

很多 Windows 开发者配置 SSH 失败（例如明明在 PowerShell 里 `ssh -T` 成功了，但用 Git 推代码却报错），根源在于 **Windows 系统上往往同时存在两套 OpenSSH**：

### 2.1 Windows 原生 OpenSSH 与 Git Bash 自带 SSH 的区别

| 对比项 | Windows 原生 OpenSSH | Git for Windows (Git Bash) 自带 OpenSSH |
| :--- | :--- | :--- |
| **可执行文件路径** | `C:\Windows\System32\OpenSSH\ssh.exe` | `C:\Program Files\Git\usr\bin\ssh.exe` |
| **适用终端** | PowerShell、CMD、Windows Terminal | Git Bash |
| **ssh-agent 机制** | Windows 系统服务（`OpenSSH Authentication Agent`），支持开机自启并持久化密码 | 临时进程（`eval "$(ssh-agent -s)"`），仅在当前 Bash 会话有效 |
| **密钥存储目录** | `C:\Users\<用户名>\.ssh\`（即 `$env:USERPROFILE\.ssh`） | `~/.ssh/`（默认也映射到 `C:\Users\<用户名>\.ssh\`） |

:::important[核心原则]
**两套 SSH 的 `ssh-agent` 互不通信！**  
如果你在 Windows 服务中启动了原生 `ssh-agent` 并添加了密钥，但 Git 默认仍在使用 Git Bash 自带的 `ssh.exe`，就会出现“明明加了密钥却还要输密码”或“找不到代理”的问题。本文第 **6.1 节**会教你如何一行命令彻底统一它们。
:::

### 2.2 检查环境与已有密钥

打开 **PowerShell**（Windows 推荐）或 **Git Bash / macOS / Linux 终端**，先检查 Git 和 SSH 是否就绪，以及本地是否已有密钥：

**Windows PowerShell：**

```powershell
# 1. 检查 Git 与 OpenSSH 版本
git --version
ssh -V

# 2. 查看 ~/.ssh 目录下是否已有密钥（若目录不存在会提示找不到，属于正常现象）
Get-ChildItem -Force "$env:USERPROFILE\.ssh"
```

**Git Bash / macOS / Linux：**

```bash
git --version
ssh -V
ls -la ~/.ssh
```

如果你已经看到类似 `id_ed25519` 和 `id_ed25519.pub`（或 `id_rsa` / `id_rsa.pub`）的文件，说明此前已经生成过密钥，可以直接跳到第 4 节复用，或者继续第 3 节生成新的专用密钥。

---

## 3. 生成 SSH 密钥对并托管到 ssh-agent

### 3.1 生成 Ed25519 密钥对

在 **PowerShell** 或 **Git Bash / macOS / Linux** 中执行以下命令（将邮箱替换为你的 GitHub 注册邮箱）：

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

> 若因兼容老旧系统必须使用 RSA，可执行：`ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`

执行后会依次出现三个交互提示：

1. **保存路径**：
   ```text
   Enter file in which to save the key (C:\Users\YourName/.ssh/id_ed25519):
   ```
   - 单账号直接按 **Enter** 使用默认路径即可。
   - 若要配置多账号（如区分个人与公司），可输入自定义路径，例如 `C:\Users\YourName\.ssh\id_ed25519_work`（Git Bash 下为 `~/.ssh/id_ed25519_work`）。

2. **密码短语（Passphrase）**：
   ```text
   Enter passphrase (empty for no passphrase):
   Enter same passphrase again:
   ```
   - 建议设置一个密码短语以提高安全性（即使私钥文件泄露，他人也无法直接使用）；配合下文配置的 `ssh-agent`，日常使用**无需每次输入**。
   - 如果确认设备绝对安全且希望完全省事，也可直接两次按 **Enter** 留空。

生成成功后会看到随机艺术图（randomart image），此时 `.ssh` 目录下会多出两个文件：
- `id_ed25519`：私钥（严禁泄露）
- `id_ed25519.pub`：公钥（用于上传到 GitHub）

### 3.2 启动并持久化 ssh-agent

请根据你的操作系统与使用习惯选择对应方式：

#### 方式 A：Windows 原生 OpenSSH 服务（强烈推荐）

Windows 10/11 内置了 `OpenSSH Authentication Agent` 服务，设为自动启动后，添加一次密钥即可跨重启持久生效（即使设置了密码短语也不必每次开机重新输入）。

以**管理员身份运行 PowerShell**，执行：

```powershell
# 将 ssh-agent 服务设为自动启动并立即启动
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent

# 检查服务状态（应显示 Running）
Get-Service ssh-agent
```

> 如果你的系统中提示找不到 `ssh-agent` 服务，请打开 `Windows 设置 -> 系统 -> 可选功能 -> 查看功能`，安装 **OpenSSH 客户端**。

#### 方式 B：Windows Git Bash 临时/自动脚本方式

如果你习惯只在 Git Bash 中操作且不想改动系统服务，可以临时启动：

```bash
eval "$(ssh-agent -s)"
```

为了避免每次打开 Git Bash 都要手动启动，可以在 `~/.bashrc`（若不存在则新建）末尾加入官方推荐的自启片段：

```bash
env=~/.ssh/agent.env

agent_load_env () { test -f "$env" && . "$env" >| /dev/null ; }
agent_start () {
    (umask 077; ssh-agent >| "$env")
    . "$env" >| /dev/null ; }

agent_load_env
agent_run_state=$(ssh-add -l >| /dev/null 2>&1; echo $?)

if [ ! "$SSH_AUTH_SOCK" ] || [ $agent_run_state = 2 ]; then
    agent_start
    ssh-add ~/.ssh/id_ed25519
elif [ "$SSH_AUTH_SOCK" ] && [ $agent_run_state = 1 ]; then
    ssh-add ~/.ssh/id_ed25519
fi
unset env
```

#### 方式 C：macOS 与 Linux

- **macOS**：启动代理并将密码短语存入系统钥匙串（Keychain）：
  ```bash
  eval "$(ssh-agent -s)"
  ssh-add --apple-use-keychain ~/.ssh/id_ed25519
  ```
- **Linux**：
  ```bash
  eval "$(ssh-agent -s)"
  ssh-add ~/.ssh/id_ed25519
  ```

### 3.3 将私钥添加到 ssh-agent

在普通 **PowerShell**（对应方式 A）或 **Git Bash / Linux** 中执行：

```powershell
# Windows PowerShell
ssh-add "$env:USERPROFILE\.ssh\id_ed25519"

# 查看已加载到代理中的密钥指纹
ssh-add -l
```

```bash
# Git Bash / Linux
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

若密钥设置了密码短语，此时输入一次即可；如果使用 Windows 原生 `ssh-agent` 服务，私钥会被安全地持久化托管在系统后台。

---

## 4. 将公钥添加到 GitHub 并测试连通性

### 4.1 一键复制公钥内容

切勿用 Word 等富文本编辑器打开公钥，也不要手动选中复制导致多出换行或空格。请直接用命令复制**完整公钥**：

**Windows PowerShell：**

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | Set-Clipboard
```

**Windows Git Bash：**

```bash
clip < ~/.ssh/id_ed25519.pub
```

**macOS：**

```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

**Linux（X11 / Wayland）：**

```bash
# X11
xclip -selection clipboard < ~/.ssh/id_ed25519.pub
# 或 Wayland
wl-copy < ~/.ssh/id_ed25519.pub
```

公钥内容格式通常如下（以 `ssh-ed25519` 开头，末尾是你的邮箱注释）：

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx your_email@example.com
```

### 4.2 在 GitHub 中添加 SSH Key

1. 登录 [GitHub](https://github.com/)，点击右上角头像 → **Settings**。
2. 在左侧导航栏找到 Access 分类下的 **SSH and GPG keys**。
3. 点击右上角绿色按钮 **New SSH key**。
4. 填写表单：
   - **Title**：填写易于识别的设备名称（例如 `Windows-Desktop-Home` 或 `ThinkPad-Work`）。
   - **Key type**：保持默认的 **Authentication Key**（如果后续需要做 Commit 签名，需再添加一次选 **Signing Key**）。
   - **Key**：直接粘贴刚才复制到剪贴板的公钥内容。
5. 点击 **Add SSH key**，按提示完成二次验证（密码 / Passkey / 2FA）即可保存。

### 4.3 测试 SSH 连接与核对主机指纹

回到终端，运行测试命令：

```bash
ssh -T git@github.com
```

首次连接 GitHub 时，系统会提示确认主机指纹（防止中间人攻击）：

```text
The authenticity of host 'github.com (20.205.243.166)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

> 可以前往 [GitHub 官方 SSH 指纹文档](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) 核对指纹（Ed25519 指纹固定为 `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`），确认无误后输入 `yes` 并回车。

看到以下欢迎语即代表认证成功：

```text
Hi Meteor-Comet! You've successfully authenticated, but GitHub does not provide shell access.
```

> 注：GitHub 不提供交互式 Shell 登录，看到 `does not provide shell access` 是完全正常的成功提示。

---

## 5. 配置 ~/.ssh/config 与多账号管理

通过 `~/.ssh/config` 文件，可以显式指定主机对应的私钥、用户名、端口与代理规则，避免多个密钥混用导致认证失败。

### 5.1 创建与编辑配置文件

**Windows PowerShell：**

```powershell
# 若目录不存在则创建
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh" | Out-Null

# 创建或打开配置文件（使用记事本或 VS Code）
if (-not (Test-Path "$env:USERPROFILE\.ssh\config")) {
    New-Item -ItemType File -Path "$env:USERPROFILE\.ssh\config" | Out-Null
}
notepad "$env:USERPROFILE\.ssh\config"
# 如果安装了 VS Code，也可以用：code "$env:USERPROFILE\.ssh\config"
```

**Git Bash / macOS / Linux：**

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
touch ~/.ssh/config && chmod 600 ~/.ssh/config
vim ~/.ssh/config   # 或 nano ~/.ssh/config / code ~/.ssh/config
```

:::warning[Windows 记事本保存注意事项]
使用 Windows 记事本新建文件时，务必确认文件名是 `config`（**没有任何扩展名**），不要保存成了 `config.txt`！可在 PowerShell 中用 `Get-ChildItem "$env:USERPROFILE\.ssh"` 检查。
:::

### 5.2 单账号标准配置

如果你只有一个 GitHub 账号，写入以下基础配置即可：

```text
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

- `IdentitiesOnly yes` 非常重要：它强制 SSH 只使用这里指定的私钥，而不会把 `ssh-agent` 里所有的密钥都轮流试一遍（避免超过服务端最大尝试次数报错）。
- 在 Windows OpenSSH 与 Git Bash 中，`~` 均能正确解析到当前用户主目录。

### 5.3 多账号与多平台管理（GitHub / GitLab / Gitee）

当你需要同时使用**个人 GitHub**、**公司 GitHub** 以及 **Gitee / GitLab** 时，可以通过不同的 `Host` 别名隔离密钥：

```text
# 个人 GitHub 账号（默认）
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes

# 公司 GitHub 账号（使用别名 github-work）
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes

# 公司内部 GitLab
Host gitlab.company.com
    HostName gitlab.company.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes

# Gitee 码云
Host gitee.com
    HostName gitee.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes
```

**使用别名克隆与测试：**

```bash
# 测试公司账号连通性
ssh -T git@github-work

# 使用公司别名克隆仓库（注意把原 URL 中的 github.com 替换为别名 github-work）
git clone git@github-work:company-org/project.git
```

### 5.4 配合 Git includeIf 按目录自动切换身份

多账号场景下，除了 SSH 密钥要隔离，Git 提交记录中的 `user.name` 和 `user.email` 也往往需要区分（个人邮箱 vs 公司邮箱）。可以在 `~/.gitconfig` 中利用 `includeIf` 实现**进入不同文件夹自动切换身份**：

在 `C:\Users\<用户名>\.gitconfig`（即 `~/.gitconfig`）中添加：

```ini
# 默认全局个人配置
[user]
    name = PersonalName
    email = personal@example.com

# 当仓库位于 D:/Work/ 目录下时，自动加载公司配置
[includeIf "gitdir:D:/Work/"]
    path = ~/.gitconfig-work
```

然后在 `C:\Users\<用户名>\.gitconfig-work` 中写入公司身份：

```ini
[user]
    name = WorkName
    email = work@company.com
```

这样一来，你在 `D:/Work/` 下的任何仓库提交代码时，都会自动使用公司邮箱，完全无需每个仓库手动 `git config`。

---

## 6. 配置 Git 使用 SSH

### 6.1 统一 Windows Git 的 SSH 客户端（重要）

如果你在 **3.2 节**选择了 **方式 A（Windows 原生 `OpenSSH Authentication Agent` 服务）**，务必执行以下命令告诉 Git 使用 Windows 系统自带的 `ssh.exe`，而不是 Git Bash 自带的 `ssh.exe`：

```powershell
# PowerShell 中执行
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

验证是否生效：

```powershell
git config --global core.sshCommand
# 输出: C:/Windows/System32/OpenSSH/ssh.exe
```

> 这样配置后，无论你在 PowerShell、CMD、VS Code 终端还是 Git Bash 中执行 `git push`/`git pull`，都会统一走 Windows 系统的 `ssh-agent` 服务，彻底告别“在 PowerShell 好使、在 Git 报错”的割裂体验。

### 6.2 配置 Git 用户信息

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"

# 查看当前全局配置
git config --global --list
```

### 6.3 使用 SSH 克隆仓库或迁移现有 HTTPS 仓库

**1. 克隆新仓库：**

在 GitHub 仓库页面点击绿色的 **Code** 按钮，切换到 **SSH** 标签页复制地址：

```bash
git clone git@github.com:username/repository.git
```

**2. 将已有的 HTTPS 仓库切换为 SSH：**

如果本地已有通过 HTTPS 克隆的仓库，无需重新克隆，只需修改远程地址：

```bash
# 查看当前远程地址
git remote -v
# origin  https://github.com/username/repository.git (fetch)
# origin  https://github.com/username/repository.git (push)

# 替换为 SSH 地址
git remote set-url origin git@github.com:username/repository.git

# 验证修改结果
git remote -v
# origin  git@github.com:username/repository.git (fetch)
# origin  git@github.com:username/repository.git (push)
```

测试推拉操作：

```bash
git pull
git push
```

---

## 7. 网络优化：443 端口与代理穿透

在国内网络环境或企业内网防火墙下，SSH 默认的 **22 端口**经常被屏蔽或严重丢包，导致 `Connection timed out`。下面提供两种经过实战验证的解决方案。

### 7.1 方案一：走 443 端口绕过 22 端口封锁

GitHub 官方专门提供了 `ssh.github.com` 域名，允许通过 HTTPS 常用的 **443 端口**传输 SSH 流量。

先测试 443 端口是否可达：

```bash
ssh -T -p 443 git@ssh.github.com
```

如果测试成功，直接修改 `~/.ssh/config`，将 443 端口设为默认：

```text
Host github.com
    HostName ssh.github.com
    User git
    Port 443
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

配置完成后，所有 `git@github.com:...` 的操作都会自动走 443 端口，仓库远程地址无需任何改动。

### 7.2 方案二：通过 ProxyCommand 走本地代理

如果本机运行了科学上网/企业代理工具（假设本地 HTTP 代理端口为 `7890`，或 SOCKS5 代理端口为 `7890`），SSH 流量默认**不走系统代理**，需要通过 `ProxyCommand` 显式转发。

**Windows 环境（利用 Git 自带的 `connect.exe`）：**

Git for Windows 内置了 `connect.exe`（通常位于 `C:\Program Files\Git\mingw64\bin\connect.exe`），在 PowerShell 和 Git Bash 中都能稳定工作，比 Linux 的 `nc` 更适合 Windows。

在 `~/.ssh/config` 中配置：

```text
Host github.com
    HostName ssh.github.com
    User git
    Port 443
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    # SOCKS5 代理使用 -S，HTTP 代理使用 -H（按你的代理工具端口修改 7890）
    ProxyCommand "C:/Program Files/Git/mingw64/bin/connect.exe" -S 127.0.0.1:7890 %h %p
```

> 若你的代理仅开放了 HTTP 端口，将 `-S` 改为 `-H` 即可；如果 Git 安装在其他盘符，请相应修改 `connect.exe` 的路径。

**macOS / Linux 环境（使用 `nc`）：**

```text
Host github.com
    HostName ssh.github.com
    User git
    Port 443
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    # macOS / Linux SOCKS5 代理 (-X 5)，HTTP 代理可用 (-X connect)
    ProxyCommand nc -X 5 -x 127.0.0.1:7890 %h %p
```

---

## 8. 进阶安全与效率技巧

### 8.1 使用 SSH 密钥对 Git Commit 签名（Verified 徽章）

过去只有 GPG 密钥才能给 Git 提交打上绿色的 `Verified` 认证徽章，而 **Git 2.34+** 与 **OpenSSH 8.0+** 已原生支持直接用 **SSH 密钥**签名，配置比 GPG 简单得多。

1. **在 GitHub 添加 Signing Key**：
   进入 GitHub **Settings -> SSH and GPG keys -> New SSH key**，粘贴同一个公钥，但将 **Key type** 下拉框选为 **Signing Key**。
2. **配置本地 Git 开启 SSH 签名**：

   ```bash
   # 指定签名格式为 ssh
   git config --global gpg.format ssh

   # 指定用于签名的公钥路径（Windows 注意使用正斜杠或双反斜杠）
   git config --global user.signingkey ~/.ssh/id_ed25519.pub

   # 开启所有 commit 默认自动签名
   git config --global commit.gpgsign true
   ```

3. **配置本地验证（可选，用于 `git log --show-signature`）**：

   ```bash
   # 生成 allowed_signers 文件，格式为：<你的邮箱> <公钥完整内容>
   # 例如：your_email@example.com ssh-ed25519 AAAA...
   git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
   ```

之后每次 `git commit` 都会自动使用你的 SSH 密钥签名，推送到 GitHub 后即可看到 `Verified` 认证标识。

### 8.2 服务器 / CI 使用 Deploy Keys

如果你需要在云服务器或 CI/CD 环境中自动拉取私有仓库，**切勿**把个人主账号的私钥直接上传到服务器（一旦服务器被入侵，你名下所有仓库都会暴露）。

正确做法是：
1. 在服务器上单独生成一对密钥：`ssh-keygen -t ed25519 -C "deploy-server" -f ~/.ssh/id_ed25519_deploy`。
2. 打开对应 GitHub 仓库的 **Settings -> Deploy keys -> Add deploy key**。
3. 粘贴服务器公钥，**不要勾选** "Allow write access"（保持只读最小权限），从而将权限严格限制在单个仓库内。

### 8.3 WSL2 与 Windows 共享 SSH 密钥

如果你在 Windows 上同时使用 WSL2（Ubuntu 等），有两种推荐方式：
- **方式 1（直接调用 Windows `ssh.exe`）**：在 WSL2 内设置 `git config --global core.sshCommand "/mnt/c/Windows/System32/OpenSSH/ssh.exe"`，直接复用 Windows 的密钥和 `ssh-agent` 服务。
- **方式 2（复制密钥到 WSL2 内部）**：如果希望 WSL2 完全独立，将私钥复制到 WSL2 的 `~/.ssh/` 目录后，务必执行 `chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_ed25519`，否则会报权限错误（Windows `/mnt/c/...` 挂载路径在 WSL2 下默认权限为 777，直接读取会报错）。

### 8.4 VS Code / JetBrains / TortoiseGit 集成要点

- **VS Code**：内置 Git 插件会自动读取 `git config` 中的 `core.sshCommand` 与系统环境变量。如果 VS Code 提示输入密码短语卡死，建议确认已按 **6.1 节**启用了 Windows `ssh-agent` 服务。
- **JetBrains (IDEA / Rider / PyCharm)**：`Settings -> Version Control -> Git`，将 **SSH executable** 保持为 `Native`（使用系统配置好的 SSH 与 `ssh-agent`）。
- **TortoiseGit**：TortoiseGit 默认使用自带的 `TortoiseGitPlink.exe`（PuTTY 格式 `.ppk`），若要直接使用本文配置的 OpenSSH 密钥，需在 `TortoiseGit Settings -> Network -> SSH client` 中将其改为 `C:\Windows\System32\OpenSSH\ssh.exe`。

---

## 9. 常见问题与故障排查

### 9.1 私钥权限过高：Permissions are too open

**报错信息：**
```text
Permissions 0644 for '~/.ssh/id_ed25519' are too open.
It is required that your private key files are NOT accessible by others.
```

**解决方案：**
- **Windows PowerShell（使用 `icacls` 重置 ACL 权限，仅保留当前用户只读）：**
  ```powershell
  $keyPath = "$env:USERPROFILE\.ssh\id_ed25519"
  # 禁用继承并移除所有继承权限
  icacls $keyPath /inheritance:r
  # 仅授予当前用户完全控制或读取权限
  icacls $keyPath /grant:r "$($env:USERNAME):R"
  ```
- **Linux / macOS / WSL：**
  ```bash
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/id_ed25519
  chmod 644 ~/.ssh/id_ed25519.pub
  ```

### 9.2 找不到认证代理：Could not open a connection to your authentication agent

**报错信息：**
```text
Could not open a connection to your authentication agent.
```

**解决方案：**
- **Windows PowerShell**：`OpenSSH Authentication Agent` 服务未启动。请以管理员身份运行 PowerShell 执行：
  ```powershell
  Set-Service -Name ssh-agent -StartupType Automatic
  Start-Service ssh-agent
  ```
- **Git Bash / Linux / macOS**：当前终端未启动代理，执行：
  ```bash
  eval "$(ssh-agent -s)"
  ssh-add ~/.ssh/id_ed25519
  ```

### 9.3 连接超时：port 22: Connection timed out

**报错信息：**
```text
ssh: connect to host github.com port 22: Connection timed out
```

**解决方案：**
1. 检查本机网络与防火墙是否放行 SSH 出站流量。
2. 优先按本文 **7.1 节**切换为 `ssh.github.com` 的 **443 端口**。
3. 若处于代理环境中，按 **7.2 节**配置 `ProxyCommand`。

### 9.4 认证被拒：Permission denied (publickey)

**报错信息：**
```text
git@github.com: Permission denied (publickey).
```

**排查步骤：**
运行详细调试命令观察握手日志：

```bash
ssh -vT git@github.com
```

重点检查输出中的以下几行：
1. `Offering public key: ...`：确认实际发送的公钥路径是否为你期望的那把密钥（常见于多账号未配置 `IdentitiesOnly yes`）。
2. `ssh-add -l`：确认密钥已添加到当前使用的 `ssh-agent` 中。
3. 登录 GitHub 网页端核对 **SSH and GPG keys** 中的指纹是否与本地 `ssh-keygen -lf ~/.ssh/id_ed25519.pub` 一致，且添加时没有选错成 `Signing Key`（登录认证需要 `Authentication Key`）。

### 9.5 主机指纹异常：Host key verification failed

**报错信息：**
```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Host key verification failed.
```

**常见原因与解决：**
通常是因为代理切换、历史记录中的 GitHub 旧 RSA 指纹过期或 `known_hosts` 记录损坏。清理旧记录后重新连接并核对指纹即可：

```bash
ssh-keygen -R github.com
ssh-keygen -R ssh.github.com
ssh -T git@github.com
```

---

## 10. 总结与速查清单

### Windows 最佳实践快速配置流（5 步到位）

1. **生成密钥**：`ssh-keygen -t ed25519 -C "your_email@example.com"`
2. **启用系统服务（管理员 PowerShell）**：`Set-Service ssh-agent -StartupType Automatic; Start-Service ssh-agent`
3. **托管私钥并统一 Git**：
   ```powershell
   ssh-add "$env:USERPROFILE\.ssh\id_ed25519"
   git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
   ```
4. **复制公钥到 GitHub**：`Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | Set-Clipboard` → 粘贴至 GitHub Settings → SSH Keys
5. **测试验证**：`ssh -T git@github.com`（若 22 端口受限则配置 `ssh.github.com:443`）

### 安全注意事项

- **私钥（无 `.pub` 后缀）绝不上传、不发给他人、不提交到任何代码仓库**。
- 更换新电脑时，建议重新生成一对新密钥并注销旧设备的公钥，而不是直接拷贝旧私钥四处分发。
- 团队协作与多账号开发时，善用 `~/.ssh/config` 的 `Host` 别名与 Git `includeIf`，能避免绝大多数“身份错乱”和“权限被拒”问题。
