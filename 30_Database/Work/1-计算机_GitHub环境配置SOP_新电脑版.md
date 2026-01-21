
---
date: 2026-01-21
tags: #CS/Git #SOP #工具/GitHub #环境配置
status: done
---

# 计算机_GitHub环境配置SOP_新电脑版

## 1. 核心逻辑 (First Principles)
在新设备上使用 Git，核心是解决**“身份识别”**与**“安全通行”**两个问题：
* **签名 (Signature)**：告诉 Git “我是谁” (Name/Email)。这只是个印章，不涉及权限。
* **SSH 密钥 (Key)**：告诉 GitHub “我有权限”。这是核心门禁卡，私钥留本地，公钥上传服务器。

## 2. 配置流程 (SOP)

### 第一步：环境自检与签名配置
打开 PowerShell，依次执行以下命令：

```powershell
# 1. 确认 Git 是否安装
git --version

# 2. 配置全局签名 (注意：--global 代表这台电脑通用)
# Name 可以是任意标识，建议区分设备，例如 "Yuan Jiuda Personal Computer"
git config --global user.name "Yuan Jiuda Personal Computer"

# Email 必须与 GitHub 账号绑定的邮箱一致 (你的 GitHub 认这个邮箱)
git config --global user.email "2848858887@qq.com"

# 3. 验证配置是否生效
git config --global --list


```
### 第二步：生成 SSH 安全密钥

生成一对“公钥”和“私钥”。

PowerShell


```
# -t ed25519 是目前最安全的加密算法
# -C 后面跟邮箱作为注释
ssh-keygen -t ed25519 -C "2848858887@qq.com"


- _操作提示_：出现提示时，直接按 **3 次回车** (默认路径、不设置密码)。
    
- _成功标志_：看到一个矩形的随机字符画 (Randomart image)。

```
### 第三步：上传公钥至 GitHub (关键握手)

这是连接本地与云端的桥梁。

1. **获取公钥内容**： 在 PowerShell 中输入：
    
    PowerShell
    
    ```
    cat ~/.ssh/id_ed25519.pub
    ```
    
    _复制输出的那一长串以 `ssh-ed25519` 开头的字符（或者直接打开这个 .pub 类型的文件）。_
    
2. **GitHub 网页端操作**：
    
    - 进入 **Settings** -> **SSH and GPG keys**。
        
    - 点击 **New SSH key**。
        
    - **Title**：填设备名 (如 `Win11-Personal`)。
        
    - **Key**：粘贴刚才复制的内容。
        
    - 点击 **Add SSH key**。
        

### 第四步：最终连通性测试

验证是否配置成功。

PowerShell

```
ssh -T git@github.com
```

- _预期输出_：
    
    > `Hi yuanjiuda! You've successfully authenticated, but GitHub does not provide shell access.`