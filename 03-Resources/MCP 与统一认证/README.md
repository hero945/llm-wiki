---
tags:
  - MCP
  - 认证
  - Keycloak
created: 2026-12-11
status: 进行中
---

# MCP 与统一认证

> 2026-12-11 整理。素材来自本机 LiteLLM MCP POC 的实测，以及接 Keycloak SSO 的讨论。原理部分长期有效，环境状态部分会过期，用前先核对。

## 这组笔记回答什么

多个业务系统接到一个 MCP 网关后面时，认证怎么分层，Keycloak 能做什么、不能做什么，服务端拿到 token 之后到底怎么验，以及这套东西在这台机器上现在处于什么状态。

## 笔记索引

| 笔记 | 内容 |
|---|---|
| [[认证基础：Session、JWT 与 OIDC]] | 三种认证方式的区别、IdP 是什么、公私钥签名原理、CSRF |
| [[服务端验签流程与 Spring 配置]] | 请求进来后的完整验证链路、401 和 403 的语义、Spring 配置与两个常见坑 |
| [[LiteLLM MCP 接入 Keycloak]] | 三层授权模型、SSO 为什么不共享 session、三种上游接法、落地步骤 |

## 图示

三种认证方式的对比图，可另行打开 [[MCP 三种认证方式.html|交互版 HTML]]。

![[MCP 三种认证方式.png]]

## 五条结论

1. MCP 网关有三层：调用方的虚拟 key 决定能看到哪些工具，上游凭证由网关注入、不进客户端，每次调用落一条日志。
2. Keycloak 可以实现多系统只登录一次，靠的是 IdP 自己的 SSO 会话，各系统各自换 token，不是共享 cookie。
3. JWT 只是令牌格式，OIDC 是登录协议，现在的表单登录加服务端 session 是第三样东西，三者可以并存。
4. 服务端验签是纯本地计算，只在取公钥时依赖 IdP。必须显式校验 `aud`，Spring 默认不验。
5. 机器调用用 client_credentials。要用户级身份就用 token exchange，但 LiteLLM 的入站 JWT 链路在当前 OSS 构建里被企业版门槛拦住。

## 本机环境现状

| 组件 | 地址 | 状态 |
|---|---|---|
| Keycloak 26.4.0 | `127.0.0.1:8180` | 只有 `master` realm，`ridgeline` 未创建 |
| oauth-gateway | `8088` | 未运行，只有构建好的 jar，目录不是 git 仓库 |
| 管线服务 | `127.0.0.1:8080` | 表单登录加 SESSION，CSRF 开启；代码里没有 `APP_AUTH_MODE` 和 identity link |
| LiteLLM | `127.0.0.1:4000` | MCP 聚合正常，两个 server 共 11 个工具 |
| MCP POC | `127.0.0.1:8899` | node 进程在跑，静态 bearer |
| Postgres | `127.0.0.1:5433` | litellm 库，存虚拟 key、MCP server 和调用日志 |

## 缺口与下一步

- [ ] 建 `ridgeline` realm 和 `litellm-mcp` 服务账号 client
- [ ] 管线服务加 JWT 资源服务器，或者先用只读服务 token 过渡
- [ ] LiteLLM 的 `study_platform` 配认证，跑通 9 个 GET 工具
- [ ] 决定浏览器侧是各系统直连 Keycloak，还是做统一网关

## 相关

- [[03-Resources/MCP开源调研/能力对比|MCP 开源能力对比]]：网关选型调研，其中 LiteLLM 的认证与审计部分与本组笔记相关。
