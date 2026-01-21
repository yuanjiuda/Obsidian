---
date: 2026-01-20
tags:
  - fitness
status: done
---

# GitHub新电脑配置SOP：SSH密钥生成与连接

## 1. 背景
在新电脑（Win/Mac）上使用 Git，必须配置 SSH 公钥，否则无法 push 代码。

## 2. 核心步骤

### 第一步：环境自检
在终端输入：
```bash
git --version
git config --list