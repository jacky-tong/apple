# Mac 配置 Git 并关联 GitHub 仓库完整步骤

> 记录于 2026-05-31 | 用户: jacky-tong | 邮箱: zeyu.tong@icloud.com

---

## 一、安装 Git

Mac 系统通常已预装 Git。检查是否已安装：

```bash
git --version
```

如果未安装，会弹出 Xcode Command Line Tools 安装提示，点击安装即可。

---

## 二、配置 Git 全局用户名和邮箱

```bash
git config --global user.name "jacky-tong"
git config --global user.email "zeyu.tong@icloud.com"
```

验证配置：

```bash
git config --global --list
```

---

## 三、配置 SSH 密钥（推荐）

### 3.1 生成 SSH 密钥对

```bash
# 使用 ED25519 算法（GitHub 推荐）
ssh-keygen -t ed25519 -C "zeyu.tong@icloud.com"

# 一路回车使用默认路径 ~/.ssh/id_ed25519
# 建议不设置密码短语（直接回车），方便后续推送
```

### 3.2 将公钥添加到 GitHub

```bash
# 复制公钥内容
cat ~/.ssh/id_ed25519.pub
```

然后：
1. 打开浏览器访问 https://github.com/settings/keys
2. 点击 **New SSH key**
3. Title 填写任意名称（如 "MacBook"）
4. Key 粘贴刚才复制的公钥内容
5. 点击 **Add SSH key**

### 3.3 测试 SSH 连接

```bash
# 首次连接需要添加 GitHub 主机密钥
ssh-keyscan -t ed25519 github.com >> ~/.ssh/known_hosts

# 测试连接
ssh -T git@github.com
```

看到 `Hi <用户名>! You've successfully authenticated` 即为成功。

---

## 四、初始化本地仓库并关联 GitHub

### 4.1 初始化

```bash
# 创建项目文件夹
mkdir ~/Desktop/apple
cd ~/Desktop/apple

# 初始化 Git 仓库
git init

# 创建初始文件
echo "# apple" > README.md
git add .
git commit -m "Initial commit"
```

### 4.2 关联远程仓库

```bash
git remote add origin git@github.com:jacky-tong/apple.git

# 验证远程地址
git remote -v
```

### 4.3 推送到 GitHub

```bash
git push -u origin main
```

---

## 五、在 GitHub 上创建仓库（注意事项）

访问 https://github.com/new 创建新仓库时，**不要勾选**以下选项：
- ❌ "Add a README file"
- ❌ "Add .gitignore"
- ❌ "Choose a license"

因为这些文件会和本地已有的内容冲突，导致推送失败。本地已经初始化好了，直接推即可。

---

## 常用命令速查

| 操作 | 命令 |
|------|------|
| 查看状态 | `git status` |
| 添加文件到暂存区 | `git add .` 或 `git add <文件名>` |
| 提交 | `git commit -m "提交信息"` |
| 推送到 GitHub | `git push` |
| 拉取最新代码 | `git pull` |
| 查看提交历史 | `git log --oneline` |
| 查看远程地址 | `git remote -v` |
