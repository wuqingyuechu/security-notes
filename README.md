# 网络安全实习作品集

> 目标：2027 年 3—6 月拿到安全服务（安服）实习。
>
> 原则：**只记录授权靶场、实验室环境和 SRC 授权范围内的内容。** 客户信息、真实 IP、账号、数据一律脱敏。

---

## 目录

| 目录 | 内容 |
|---|---|
| `01-网络与HTTP/` | 网络、HTTP、DNS、TCP、HTTPS 基础 |
| `02-Web漏洞/` | SQLi、XSS、上传、越权、SSRF 等复现笔记 |
| `03-渗透报告/` | 靶机完整渗透报告 |
| `04-安服交付/` | 漏扫报告、基线核查、应急响应 |
| `05-面试与简历/` | 面试题库、简历版本、投递记录 |
| `templates/` | 笔记和报告模板 |

---

## 12 周进度

| 周次 | 主题 | 状态 | 产出 |
|---|---|---|---|
| 第 1 周 | 网络/HTTP/Linux/Web 基础 | 进行中 | 环境清单 + 2 篇笔记 |
| 第 2 周 | SQL 注入 | 未开始 | 5 篇复现 |
| 第 3 周 | XSS/CSRF | 未开始 | 4 篇复现 |
| 第 4 周 | 上传/包含/命令执行/越权 | 未开始 | 4 篇复现 |
| 第 5 周 | SSRF/XXE/SSTI/反序列化 | 未开始 | 3 篇复现 |
| 第 6 周 | 渗透流程 + 靶机 | 未开始 | 2 份渗透报告 |
| 第 7 周 | 漏扫/基线/应急 | 未开始 | 3 份安服交付物 |
| 第 8 周 | 等保基础 + 简历 | 未开始 | 1 份差距分析 + 简历 |
| 第 9 周 | 作品集 + 面试题 | 未开始 | 作品集 + 题库 |
| 第 10 周 | 面试 + 补短板 | 未开始 | 面试复盘 |
| 第 11 周 | 二轮投递 | 未开始 | 累计 45—55 家 |
| 第 12 周 | offer 选择 | 未开始 | 至少 1 个 offer |

> 每周日更新这张表。状态用：未开始 / 进行中 / 已完成。

---

## 每篇笔记的结构

1. 一句话结论
2. 原理
3. 环境与复现步骤
4. 请求/响应或关键截图
5. 影响
6. 修复建议
7. 参考链接
8. 我的思考

---

## Git 初始化

本机如果还没有 Git，先安装：<https://git-scm.com/download/win>

安装后打开 PowerShell，进入本目录：

```powershell
cd security-notes
git --version
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

在 GitHub 新建一个**空仓库**（不要勾选 README），然后：

```powershell
git init
git add .
git commit -m "init: security notes"
git branch -M main
git remote add origin https://github.com/你的用户名/security-notes.git
git push -u origin main
```

以后每次写完笔记：

```powershell
git add .
git commit -m "notes: add http basics"
git push
```

如果不想用命令行，可以安装 GitHub Desktop，把 `security-notes` 文件夹添加进去，提交后点 Push。

---

## 安全提醒

- 不上传客户数据、真实漏洞利用细节、账号密码、内网 IP。
- 不上传未授权的扫描结果。
- 靶场截图也要检查是否包含个人信息。
- 公开仓库不要放简历中的手机号、身份证号等隐私。
