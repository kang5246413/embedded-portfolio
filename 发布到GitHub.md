# 发布到 GitHub（三步）

这个文件夹已经是一个**本地 git 仓库**，并且已经完成了第一次提交。剩下要做的只有：在 GitHub 上建一个空仓库 → 把远程地址填进来 → push。

## 1. 在 GitHub 建仓库

浏览器打开 <https://github.com/new>：

- Repository name：`embedded-portfolio`（或 `kangliwei-portfolio`，随意）
- 可见性：**Public**（作品集要能被面试官点开，私有的别人看不到）
- **不要**勾选 "Add a README file" / .gitignore / license（我们本地已经有 README 了，勾了反而要处理冲突）

建好后，页面上会显示仓库地址，形如：

```
https://github.com/<你的用户名>/embedded-portfolio.git
```

## 2. 把远程地址填进来

在本文件夹里打开终端（PowerShell），执行（把地址换成你自己的）：

```powershell
git remote add origin https://github.com/<你的用户名>/embedded-portfolio.git
git branch -M main
```

## 3. 登录并推送

**方式 A：用 Git Credential Manager（最简单，Windows 自带）**

```powershell
git push -u origin main
```

会弹出一个 GitHub 登录窗口，点 "Sign in with your browser" 授权即可。之后这台机器会记住凭据，以后再 push 不用输密码。

**方式 B：用 Personal Access Token**

1. 打开 <https://github.com/settings/tokens> → Generate new token (classic)
2. 勾选 `repo` 权限，生成后复制（只显示一次）
3. push 时用户名填 GitHub 用户名，密码位置粘贴这个 token

```powershell
git push -u origin main
# Username: <你的用户名>
# Password: <粘贴 token>
```

> ⚠️ **这台机器上装着 Watt Toolkit（Steam++）**，它会把 `github.com` 等域名的 hosts 指到 `127.0.0.1` 来加速。如果 push 报 `Connection refused` / `Could not resolve host`，先在 Watt Toolkit 里关掉「GitHub 加速」，或者把 hosts 里那些 `127.0.0.1 github.com` 的行删掉再试。

---

## 附：常用操作

```powershell
# 改了文件后重新发布
git add -A
git commit -m "更新：补充 xxx"
git push

# 查看我改了什么
git status
git diff

# 换掉提交人信息（如果想把占位邮箱改成你的真实邮箱）
git config user.email "你的邮箱"
git commit --amend --reset-author --no-edit
```

## 当前提交信息

- 提交人：`康立威 <kangliwei@users.noreply.github.com>`（**邮箱是占位**，想换见上面最后一条命令）
- 首个提交：`初始化：嵌入式作品集（门锁 / 四旋翼 / Linux 网关）+ 框图与实物照片`
- 内容：README.md、作品集 PDF、简历 PDF、3 张框图（docs/）、2 张实物照片（photos/）、作品集 docx 源文件（source/）
