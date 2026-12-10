---
tags:
  - MCP
  - LiteLLM
  - Keycloak
  - 认证
created: 2026-12-11
status: 进行中
---

# LiteLLM MCP 接入 Keycloak

## 术语先说清

上游指被调用的后端服务，下游指发起调用的一方。这是代理和网关的惯例，站在 LiteLLM 的位置，Claude Code 是下游，8080 和 8899 是上游。微服务依赖图里有时反过来用，按“谁依赖谁”说被调用方是下游，看到这个词要先确认语境。

请求逆流而上，响应顺流而下。所以请求是下游到上游，数据和响应是上游到下游，两种说法都对。

## 三层授权模型

### 第一层，调用方的虚拟 key

Claude Code 连 `http://127.0.0.1:4000/mcp` 时带的是 `x-litellm-api-key`，一个普通虚拟 key，不是 master key。网关按这条 key 关联的 `LiteLLM_ObjectPermissionTable` 记录决定它能看到哪些 server 和哪些工具。

本机实测，这条 key 的 alias 是 `claude-code-litellm`，权限里列了 `pipeline_poc` 和 `study_platform` 两个 server，以及 9 加 2 共 11 个工具名。库里另有测试 key 只列了 `pipeline_overview`、只声明 server 不列工具、什么都不声明三种，`require_key_mcp_access_defined: true` 让最后一种看不到任何工具。

结论，工具可见性由数据库里的 key 权限决定，不是由配置文件里的请求头决定。

### 第二层，上游凭证托管

客户端只带 LiteLLM key，不带业务系统凭证。调用 `pipeline_poc` 时，网关把 `MCP_POC_TOKEN` 拼成 `Authorization: Bearer`，发给 `127.0.0.1:8899/mcp`。值在 `deploy/local/.env`（被 `.gitignore` 忽略），`config.source.yaml` 里只写 `auth_value: os.environ/MCP_POC_TOKEN`。

`study_platform` 是通过 UI 或 API 注册进 `LiteLLM_MCPServerTable` 的，读取 8080 的 `/v3/api-docs` 生成工具。本机实测它的 `auth_type` 是空，`credentials` 和 `static_headers` 是空对象，`env_vars` 是空数组，所以网关没有任何凭证可注入，调用返回 401。这解释了 9 个工具能列出来但一调就失败。

凭证两种存放方式，config 里用环境变量引用，UI 填的进数据库 `credentials` 字段并用 `LITELLM_SALT_KEY` 加密。还有 `LiteLLM_MCPUserCredentials` 表做每用户凭证，本机是 0 行。

### 第三层，调用日志

每次 `tools/list` 和工具调用都在 `LiteLLM_SpendLogs` 落一行。`call_type` 是 `list_mcp_tools` 或 `call_mcp_tool`，`model` 写成 `MCP: server-tool`，`mcp_namespaced_tool_name` 是 `server/tool`，还带 `request_id`、`api_key` 哈希、`status`、`request_duration_ms`。

本机实测两条，`pipeline_overview` 是 success，20 毫秒；`study_platform/overview` 是 failure，37 毫秒，就是 401 那次。失败调用同样有记录。另有 `LiteLLM_SpendLogToolIndex` 和 `LiteLLM_DailyToolSpend` 做按工具聚合。`LiteLLM_AuditLog` 是企业版的管理操作审计，和工具调用不是一回事。

## Keycloak 的只登录一次

Keycloak 能实现多系统只登录一次，这是它的核心能力。机制不是共享 session，而是 IdP 的 SSO 会话。

用户第一次打开系统 A，被重定向到 Keycloak 登录，成功后 Keycloak 在自己的域上种 `KEYCLOAK_IDENTITY` cookie。打开系统 B，B 也重定向到 Keycloak，Keycloak 看到浏览器已有会话，直接发授权码，不再显示登录页。A 和 B 各自持有自己的 session 或 token，互相不共享，共享的是 IdP 那一个会话。

所以“各后端共用一个 session cookie”走不通。`KEYCLOAK_IDENTITY` 只属于 IdP 的域，8080 和 4000 的服务端拿不到，也不该拿。正确做法是每个系统都去 IdP 换自己的 token。

前提是同一 realm、各自配 client 和 redirect URI、主入口走 OIDC 跳转。保留自己的表单登录页的系统要再输一次密码，SSO 就断了。

## 三种上游接法

### client_credentials，先做这个

OSS 版就能用，代码里没有企业版门槛。Keycloak 建一个 confidential client，开 Service accounts enabled，加 Audience mapper 把服务的 `aud` 写进 token。LiteLLM 每个 server 配 `auth_type: oauth2` 和 `oauth2_flow: client_credentials`。

```yaml
mcp_servers:
  study_platform:
    url: "http://127.0.0.1:8080"
    spec_path: "http://127.0.0.1:8080/v3/api-docs"
    transport: "http"
    auth_type: "oauth2"
    oauth2_flow: "client_credentials"
    token_url: "http://localhost:8180/realms/ridgeline/protocol/openid-connect/token"
    client_id: "litellm-mcp"
    client_secret: "os.environ/LITELLM_MCP_CLIENT_SECRET"
    scopes: ["pipeline-api"]
```

token 五分钟有效，网关到期前重新取，不存在 session 过期、单点登录踢人、改密失效。新增服务只加一个 audience 和一条 server 记录。

代价是上游看到同一个服务账号。管线用 identity link 表把 Keycloak 的 `sub` 绑本地账号，服务账号的 `sub` 就绑一个只读功能账号。所有 Claude Code 用户共享这个上游身份，行级数据权限没有了。用户级区分仍在 LiteLLM 层，虚拟 key 决定工具，日志记 key 哈希。只读的管线总览、里程碑这类工具，这个粒度通常够。

### token exchange，要用户级审计时

RFC 8693，拿用户自己的 token 换每个上游 audience 的 token。上游看到真实用户，审计和权限都对。

Keycloak 26 支持，但属于 preview，启动要加 `--features=token-exchange`，客户端要允许被换取。LiteLLM 配 `auth_type: oauth2_token_exchange`、`token_exchange_endpoint`、`audience`、`client_id`、`client_secret`。

门槛在入口。要让 LiteLLM 拿到用户 JWT，Claude Code 连 `/mcp` 时就不能只发虚拟 key。当前 OSS 构建里，MCP 入站的 JWT 和 OAuth2 introspection 校验走 `premium_user` 判断（`litellm/proxy/mcp_server/auth/user_api_key_auth_mcp.py`），IdP token exchange 也明确写了企业版（`litellm/proxy/mcp_server/idp_token_exchange.py`）。所以要么上企业版，要么接受“网关侧有用户、上游是服务账号”的折中。

### 每用户交互授权

上游只支持浏览器登录、不认 JWT 时用。LiteLLM 每个 server 走 authorization code，用户第一次授权，refresh token 存 `LiteLLM_MCPUserCredentials`，之后由网关续期。不是共享 session，是每个用户对每个上游各一份授权。

## 本机落地路径

1. Keycloak 建 `ridgeline` realm 和 `litellm-mcp` 服务账号 client，加 `pipeline-api` 的 audience mapper。这一步不依赖任何人。
2. 管线服务加 JWT 资源服务器，`aud` 定 `pipeline-api`，`sub` 对上 identity link 表查角色。或者短期先用只读服务 token 过渡。
3. LiteLLM 把 `study_platform` 从空认证改成 `client_credentials`，验证 9 个 GET 工具。9 个工具对应的接口全是 GET，范围天然只读。
4. POC 从静态 bearer 换成校验同一 realm 的 JWT。
5. 需要用户级审计再上 token exchange。

浏览器侧另算。系统少就各自接 OIDC，网关只在统一入口、老系统改不动、统一登出时才值得做。

## 2026-12-11 核对的现状

- Keycloak 26.4.0 在 8180，只有 `master` realm，`ridgeline` 返回 Realm does not exist。
- oauth-gateway 只有构建好的 jar，8088 未运行，目录不是 git 仓库。
- 管线服务源码（master 和 `origin/feature_sso`）里没有 `APP_AUTH_MODE`、`APP_AUTH_ISSUER`、`hd_plt_identity_link`。gateway README 描述的 sso 模式是设计稿。
- 管线 8080 当前是表单登录加 SESSION（Spring Session JDBC），CSRF 开启，密码 Argon2，登录失败会锁账户，同一账号只保留最新 session。
- LiteLLM 4000 的 MCP 聚合正常，虚拟 key `claude-code-litellm` 有 11 个工具权限。
- `study_platform` 在 `LiteLLM_MCPServerTable` 里认证为空，调用返回 401。

## 相关

- [[认证基础：Session、JWT 与 OIDC]]
- [[服务端验签流程与 Spring 配置]]
- [[03-Resources/MCP开源调研/能力对比|MCP 开源能力对比]]
