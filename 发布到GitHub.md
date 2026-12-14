# 仓库状态：已发布

- 仓库地址：<https://github.com/kang5246413/embedded-portfolio>（Public）
- 默认分支：`main`
- 本机已配置好 `origin` 与登录凭据，之后更新只需三步：

```powershell
git add -A
git commit -m "更新：说明改了什么"
git push
```

## 两个注意点

1. **提交邮箱**：本机已设为 `268938636+kang5246413@users.noreply.github.com`（GitHub 匿名邮箱）。
   直接用 QQ 邮箱提交会被 GitHub 拒绝（`GH007: Your push would publish a private email address`），因为账号里开了「阻止命令行推送暴露我的邮箱」。
   若想在提交记录里显示 QQ 邮箱，去 <https://github.com/settings/emails> 把该邮箱设为公开，或关掉这条保护。
2. **网络**：这台机器装着 Watt Toolkit（Steam++），hosts 里 `github.com` 指向 `127.0.0.1`，由它做本地加速。
   所以 push 前要保证 Steam++ 正在运行；若报 `Connection refused`，先在 Steam++ 里把「GitHub 加速」打开。

## 内容清单

| 路径 | 内容 |
| --- | --- |
| `README.md` | 三个项目的做法与难点排查记录、技术栈、在线版链接 |
| `docs/` | 3 张系统框图（门锁任务划分 / 四旋翼姿态链路 / 网关线程数据流） |
| `photos/` | 门锁 3 张 + 飞控 4 张（原理图、PCB 2D、PCB 3D、裸板与整机）+ 飞控实拍视频 |
| `康立威-嵌入式作品集.pdf` | 作品集 PDF |
| `康立威-简历-嵌入式.pdf` | 简历 PDF |
| `source/` | 作品集 docx 源文件 |

在线版（含 4 个项目、示意图与视频）：<https://qcn7w6z5sncn.doubao.link/app/app_17kyrxn82dx>
