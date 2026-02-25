Welcome to the my-backend-demo wiki!
# ## ### **_``_**
# 🗓️ 2026.02.25 学习笔记：Git + GitHub 环境搭建与基础操作

## 🎯 今日目标
- 搭建本地开发环境（VS Code、Go、Git、WSL）
- 注册并配置 GitHub 账号
- 掌握 Git 基础命令，实现本地代码与远程仓库的同步

---

## ⚙️ 一、环境搭建

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| **VS Code** | 代码编辑器 | 官网下载安装，安装后配置 Go 插件 |
| **Go语言** | 后端开发语言 | 官网下载安装包，配置环境变量，VS Code 安装 Go 插件及工具（如 gopls、dlv 等） |
| **Git** | 版本控制工具 | 官网下载安装，安装后配置用户信息（`git config --global user.name/email`） |
| **WSL** | Windows 下的 Linux 子系统 | PowerShell 执行 `wsl --install`，安装后更新内核（`wsl --update`），获得 Linux 环境支持 |

> ✅ **注意**：WSL 安装后可以在 Windows 上直接使用 Linux 命令行，方便后续开发。

---

## 🐙 二、GitHub 配置

1. **注册账号**：在 [GitHub](https://github.com) 完成注册，用户名 `TimeCraker`。
2. **创建仓库**：
   - 点击右上角 `+` → **New repository**
   - 仓库名：`my-backend-demo`
   - 选择 Public，**不勾选** “Add a README”（本地已有 README，避免冲突）
3. **生成 SSH 密钥并添加到 GitHub**（可选，但推荐）：
   ```bash
   ssh-keygen -t ed25519 -C "你的邮箱"
   ```
   将公钥（`~/.ssh/id_ed25519.pub`）内容添加到 GitHub 的 **Settings → SSH and GPG keys** 中。

---

## 🔗 三、本地仓库与远程仓库关联

1. **在本地创建项目文件夹并初始化为 Git 仓库**
   ```bash
   cd Desktop
   mkdir my-backend-demo
   cd my-backend-demo
   git init
   ```

2. **添加远程仓库地址（以 HTTPS 为例）**
   ```bash
   git remote add origin https://github.com/TimeCraker/my-backend-demo.git
   ```
   验证：`git remote -v`

3. **拉取远程已有文件（如有）并合并**
   ```bash
   git pull origin main --allow-unrelated-histories
   ```
   （如果远程有 README 或 .gitignore，会合并到本地）

4. **添加本地文件并首次推送**
   ```bash
   echo "# My Backend Demo" > README.md
   git add .
   git commit -m "Initial commit"
   git push -u origin main
   ```

---

## 🔁 四、日常 Git 工作流（重要）

每天开始工作前和结束后，遵循以下步骤：

```bash
# 1. 开始写代码前：同步远程最新版本（避免冲突）
git pull

# 2. 编写/修改代码（在本地进行）

# 3. 完成后：将改动添加到暂存区
git add .

# 4. 提交到本地仓库，并附上清晰说明
git commit -m "本次修改的简要描述"

# 5. 推送到 GitHub 远程仓库
git push
```

> ✅ **注意**：
> - `git add .` 会添加当前目录下所有改动（包括新增、修改、删除）。如果有不需要追踪的文件（如编译产物），务必创建 `.gitignore` 文件并在其中列出。
> - 首次推送时使用 `-u` 参数建立本地分支与远程分支的关联，之后只需 `git push`。
> - 如果在 `git push` 时被拒绝（提示远程有更新），先执行 `git pull` 合并，再重新 `push`。

---


## 📌 六、下一步建议
- 熟悉 Markdown 语法，用它在 GitHub 上写笔记（如创建 `NOTES.md` 或使用 Wiki）。
- 学习 `.gitignore` 的写法，避免将临时文件、IDE 配置等上传到仓库。
- 开始编写你的后端 Demo，并用 Git 记录每次进展。

---

## 🧾 今日总结
今天完成了从零到一的飞跃：搭建了开发环境、注册 GitHub、创建仓库、掌握 Git 基础命令，并成功将本地代码推送到了云端。
你已经拥有了一个可靠的代码备份和版本管理工具，接下来可以专注于写代码了！每天结束时用 `git add/commit/push` 记录你的成果，GitHub 会自动生成你的开发历程。
