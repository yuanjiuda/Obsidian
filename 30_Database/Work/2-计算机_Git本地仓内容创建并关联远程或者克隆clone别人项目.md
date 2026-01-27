---
date: 2026-01-21
tags: #CS/Git #GitHub #版本控制 #SOP
status: done
---

# 计算机_Git多分支同步与远程关联记录

## 1. 核心逻辑 (First Principles)
* **分支 (Branch)**：是并行的时间线。默认分支通常叫 `main`，但为了区分不同设备（如 PC、Mac），可以自定义分支名。
* **上游 (Upstream)**：本地分支必须与远程分支建立“绑定关系”，才能实现自动同步。命令 `--set-upstream` 就是在建立这条管道。

## 2. 操作复盘 (Operation Log)

### 阶段一：本地分支重命名
你没有使用默认的 `master` 或 `main`，而是将其个性化。

```powershell
# 1. 查看当前状态
git status
# 结果：On branch master (默认是 master)

# 2. 强制重命名分支
git branch -m MyPersonalComputer

# 3. 验证结果
git branch
# 结果：* MyPersonalComputer (星号代表当前所在分支)

```

### 阶段二：关联远程并推送

将本地的自定义分支，完整刻录到 GitHub。
```powershell
# 1. 关联远程仓库 (Socket 连接)
git remote add origin git@github.com:yuanjiuda/Obsidian.git

# 2. 验证连接 (自检)
git remote -v
# 预期输出：fetch 和 push 地址均为你的 SSH 地址

# 3. 推送并绑定上游 (关键一步)
# 因为远程没有 MyPersonalComputer 分支，直接push，然后根据提示走
git push

git push --set-upstream origin MyPersonalComputer
```
### 怎么下载别人仓库到本地：纯浏览/使用 (Clone & Pull) *适用：只需下载代码运行，偶尔同步作者的更新，不打算把自己的修改传回去

***步骤：** 
1. **复制链接**：在 GitHub 仓库页 -> 🟢 Code -> SSH (推荐) 或 HTTPS。 
2. **克隆 (Clone)**： * 打开 PowerShell，**进入你想存放项目的父目录** (比如 `cd D:\Code`)。 * **不要** `git init`，直接执行： ```powershell git clone <仓库地址> ``` 
3. **后续更新 (Track)**： * 过了一个月，作者更新了功能。你只需进入该文件夹： ```powershell cd <项目文件夹> git pull ``` * *效果*：自动下载最新代码并合并到你的本地。 ---
## 常用指令速查

|**指令**|**作用**|**备注**|
|---|---|---|
|`git branch -m <新名字>`|重命名当前分支|本地操作，不影响远程。|
|`git remote -v`|查看远程关联信息|Debug 专用。|
|`git push -u origin <分支名>`|推送并绑定|`-u` 等同于 `--set-upstream`。|