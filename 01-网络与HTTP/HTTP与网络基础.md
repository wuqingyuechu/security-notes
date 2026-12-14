# HTTP 与网络基础

> 目标：能用自己的话解释“浏览器输入 URL 到页面显示发生了什么”，并能用 curl、浏览器开发者工具、Burp、Wireshark 验证。

---

## 1. 先记一张全局图

```text
浏览器
  → DNS 解析域名，拿到 IP
  → 与服务器建立 TCP 连接（三次握手）
  → 如果是 HTTPS，再做 TLS 握手
  → 发送 HTTP 请求
  → 服务器处理，返回 HTTP 响应
  → 浏览器解析 HTML/CSS/JS，加载资源，渲染页面
```

---

## 2. 网络分层

| TCP/IP 层 | 常见协议 | 你要知道什么 |
|---|---|---|
| 应用层 | HTTP、HTTPS、DNS、SSH | HTTP 报文、DNS 解析 |
| 传输层 | TCP、UDP | 端口、三次握手、可靠传输 |
| 网络层 | IP、ICMP | IP 地址、路由、ping |
| 网络接口层 | Ethernet、ARP | MAC 地址、局域网通信 |

不用背 OSI 七层，但要知道：**HTTP 跑在 TCP 之上，TCP 跑在 IP 之上。**

---

## 3. IP、端口、NAT

- IP 地址定位主机，端口定位进程。
- 常见端口：
  - 22 SSH
  - 80 HTTP
  - 443 HTTPS
  - 3306 MySQL
  - 6379 Redis
  - 8080 常见 Web 替代端口
- 私有 IP：`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`。
- NAT：多个内网主机通过一个公网 IP 访问互联网。
- 网关：离开当前网段的出口。
- `ping` 使用 ICMP，能通不代表端口开放。
- `tracert`（Windows）/`traceroute`（Linux）看路由路径。

---

## 4. TCP 三次握手与四次挥手

### 三次握手

```text
客户端 → SYN → 服务器
客户端 ← SYN + ACK ← 服务器
客户端 → ACK → 服务器
```

目的：确认双方收发能力正常，并同步序列号。

### 四次挥手

```text
客户端 → FIN → 服务器
客户端 ← ACK ← 服务器
客户端 ← FIN ← 服务器
客户端 → ACK → 服务器
```

### TCP 和 UDP

| 特性 | TCP | UDP |
|---|---|---|
| 连接 | 面向连接 | 无连接 |
| 可靠性 | 可靠、有序 | 不保证 |
| 速度 | 较慢 | 较快 |
| 典型场景 | HTTP、SSH | DNS、视频、游戏 |

---

## 5. DNS 解析

```text
浏览器缓存 → 系统缓存 → 本地 DNS → 根 DNS → 顶级域 DNS → 权威 DNS
```

常见记录：

- `A`：域名 → IPv4
- `AAAA`：域名 → IPv6
- `CNAME`：别名
- `MX`：邮件服务器
- `TXT`：文本记录，常用于验证

命令：

```powershell
nslookup example.com
```

```bash
dig example.com
```

---

## 6. HTTP 请求与响应

### 请求示例

```http
GET /login?id=1 HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123
Connection: close
```

结构：

```text
请求行：方法 + 路径 + HTTP 版本
请求头：Key: Value
空行
请求体：POST/PUT 时常见
```

### 响应示例

```http
HTTP/1.1 200 OK
Server: nginx
Content-Type: text/html; charset=utf-8
Content-Length: 1234
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax

<html>...</html>
```

结构：

```text
状态行：HTTP 版本 + 状态码 + 原因短语
响应头
空行
响应体
```

### 常见方法

| 方法 | 用途 |
|---|---|
| GET | 获取资源，参数常在 URL |
| POST | 提交数据，参数常在 Body |
| PUT | 更新资源 |
| DELETE | 删除资源 |
| HEAD | 只要响应头 |
| OPTIONS | 查看支持的方法，CORS 预检会用到 |

---

## 7. 常见状态码

| 状态码 | 含义 | 安全场景 |
|---|---|---|
| 200 | 成功 | 正常响应 |
| 301/302 | 重定向 | 可能被用于跳转、SSRF 绕过 |
| 304 | 缓存未修改 | 正常 |
| 400 | 请求错误 | 参数格式问题 |
| 401 | 未认证 | 需要登录 |
| 403 | 禁止访问 | 权限不足、WAF 拦截 |
| 404 | 不存在 | 目录探测时常见 |
| 405 | 方法不允许 | 尝试换方法 |
| 500 | 服务器错误 | 可能暴露堆栈信息 |
| 502/503 | 网关/服务不可用 | 后端异常 |

---

## 8. 常见请求头与响应头

### 请求头

- `Host`：目标域名，虚拟主机靠它区分站点。
- `User-Agent`：客户端标识。
- `Accept`：希望接收的内容类型。
- `Content-Type`：请求体的格式，如 `application/json`、`application/x-www-form-urlencoded`。
- `Content-Length`：请求体长度。
- `Cookie`：携带会话信息。
- `Referer`：来源页面，CSRF 校验会看。
- `Authorization`：认证信息，如 Bearer Token。
- `X-Forwarded-For`：代理链中的客户端 IP，可能被伪造。

### 响应头

- `Set-Cookie`：设置 Cookie。
- `Content-Type`：响应体格式。
- `Content-Length`：响应体长度。
- `Location`：重定向目标。
- `Server`：服务器软件信息，可能泄露版本。
- `Access-Control-Allow-Origin`：CORS 允许的来源。
- `Content-Security-Policy`：CSP，限制脚本来源。

---

## 9. Cookie、Session、Token

- Cookie 存在浏览器端，每次请求自动带上。
- Session 存在服务器端，靠 Session ID 关联用户。
- Token（如 JWT）由客户端保存，服务器验签。

Cookie 安全属性：

| 属性 | 作用 |
|---|---|
| `HttpOnly` | 禁止 JavaScript 读取，降低 XSS 窃取风险 |
| `Secure` | 只在 HTTPS 下发送 |
| `SameSite` | 限制跨站发送，降低 CSRF 风险 |
| `Path` | 生效路径 |
| `Domain` | 生效域名 |

> 注意：`HttpOnly` 不能防 XSS 本身，只能降低 Cookie 被读走的风险。

---

## 10. HTTPS 与 TLS

HTTPS = HTTP + TLS。

TLS 握手大致做三件事：

1. 协商协议版本和加密套件。
2. 服务器出示证书，客户端验证证书链和域名。
3. 协商出会话密钥，之后用对称加密传输数据。

你要能解释：

- 为什么 HTTPS 能防窃听、防篡改。
- 证书过期、域名不匹配、自签名证书分别意味着什么。
- 抓 HTTPS 包为什么需要导入证书或做中间人代理。

---

## 11. 同源策略与 CORS

同源：协议 + 域名 + 端口都相同。

```text
https://a.com:443 和 https://a.com:443 同源
https://a.com 和 http://a.com 不同源
https://a.com 和 https://b.com 不同源
```

CORS 是服务器通过响应头允许某些跨域请求。常见头：

- `Access-Control-Allow-Origin`
- `Access-Control-Allow-Methods`
- `Access-Control-Allow-Headers`
- `Access-Control-Allow-Credentials`

> 同源策略限制的是浏览器读取响应，不是阻止请求发送。CSRF 利用的正是这一点。

---

## 12. 代理、CDN、WAF

- 正向代理：客户端配置，代理帮你访问外网。
- 反向代理：位于服务器前，转发请求到后端。
- CDN：缓存静态资源，隐藏源站 IP。
- WAF：Web 应用防火墙，按规则拦截恶意请求。

安全测试时常见：

- `X-Forwarded-For` 可能被用来伪造来源 IP。
- 403 可能是权限问题，也可能是 WAF 拦截。
- CDN 后面的真实 IP 需要通过授权方式确认，不要乱扫。

---

## 13. 动手任务

### 任务 1：curl 看请求响应

```powershell
curl -v https://example.com
```

记录：

- 请求行
- 请求头
- 响应状态码
- 响应头
- 是否发生重定向

### 任务 2：浏览器开发者工具

打开 Chrome → F12 → Network，刷新页面，点第一个请求，记录：

- Request URL
- Request Method
- Status Code
- Response Headers 里的 `Content-Type`、`Set-Cookie`
- Request Headers 里的 `Cookie`、`User-Agent`

### 任务 3：Burp 抓包改包

1. 浏览器配置 Burp 代理。
2. 打开本地 DVWA 登录页。
3. 开启 Intercept，输入用户名密码，点击登录。
4. 在 Burp 中修改用户名或参数，Forward。
5. 观察响应变化。
6. 截图，写入笔记。

### 任务 4：Wireshark 看 TCP 握手

1. 打开 Wireshark，选择上网网卡。
2. 过滤器输入 `tcp.flags.syn == 1`。
3. 访问一个 HTTP 网站。
4. 找到 SYN、SYN-ACK、ACK 三个包。
5. 截图，标注三次握手。

### 任务 5：DNS 与端口

```powershell
nslookup example.com
ping example.com
tracert example.com
```

```bash
nmap -sV scanme.nmap.org
```

记录：域名解析到哪个 IP、走了几跳、开放了哪些端口。

---

## 14. 自测 12 问

能不看笔记回答，才算过关：

- [ ] 1. 输入 URL 到页面显示，完整流程是什么？
- [ ] 2. TCP 三次握手为什么需要三次，而不是两次？
- [ ] 3. TCP 和 UDP 的区别？DNS 为什么常用 UDP？
- [ ] 4. HTTP 请求由哪几部分组成？
- [ ] 5. GET 和 POST 的区别？GET 一定不安全吗？
- [ ] 6. 301 和 302 的区别？
- [ ] 7. 401 和 403 的区别？
- [ ] 8. Cookie 和 Session 的区别？
- [ ] 9. `HttpOnly`、`Secure`、`SameSite` 分别防什么？
- [ ] 10. HTTPS 握手大致发生了什么？
- [ ] 11. 同源策略是什么？CORS 解决什么问题？
- [ ] 12. `X-Forwarded-For` 为什么可能不可信？

---

## 15. 我的笔记

### 今天最有用的 3 个点

1.
2.
3.

### 还没搞懂的问题

1.
2.

### 参考

- MDN HTTP 文档：<https://developer.mozilla.org/zh-CN/docs/Web/HTTP>
- 《图解 HTTP》
- PortSwigger Web Security Academy
