---
tags:
  - 认证
  - JWT
  - OIDC
  - Keycloak
created: 2026-12-11
status: 已沉淀
---

# 认证基础：Session、JWT 与 OIDC

## 一张图定位

- 服务端 session 认证：一种具体的认证实现，认证状态在服务端。
- OIDC：登录协议，规定应用怎么向身份提供方登录、怎么换 token。
- JWT：令牌格式，OIDC 发出来的那种字符串。
- CSRF：针对 cookie 认证的攻击与防护，属于安全问题，和前三者不在一个层次。

## 现在的服务端 session

用户提交账号密码，服务端查库比对 Argon2 哈希，成功后建一个服务端会话，写进 `hd_plt_spring_session` 表，浏览器只拿到一个随机串放在 `SESSION` cookie 里。之后每个请求，服务端拿随机串查会话。

认证状态在服务端，客户端手里只有一个不透明的编号，不含任何信息。好处是能随时踢人，改密码、停用账号、统一登出都是删会话，立即生效。代价是有状态，每个请求都要查会话存储，横向扩容要把会话共享出去。管线服务默认空闲 30 分钟过期。

## JWT

`header.payload.signature` 三段。payload 放声明，常见的有 `sub`（谁）、`iss`（谁签发）、`aud`（给哪个系统用）、`exp`（过期时间）、角色或 scope。签名保证内容没被篡改，但默认不加密，任何人都能解开 payload，所以别放敏感数据。

资源服务器验它只需要三步，用 IdP 公钥验签，核对 `iss` 和 `aud`，看 `exp` 有没有过期。不查库，不存会话，完全无状态。代价是签发后在过期前作废不了，只能靠短有效期、黑名单或 introspection 补。所以 access token 一般只活五分钟，靠 refresh token 续。

JWT 只是格式，谁都能自己签，跟 OIDC 没有必然关系。

## OIDC

架在 OAuth 2.0 上的身份认证标准。规定应用怎么把用户重定向到 IdP 登录，怎么用授权码换 token，怎么通过 `.well-known/openid-configuration` 发现端点，怎么登出。Keycloak 是 OIDC 的一个实现。

它输出的 access token 和 ID token 通常都是 JWT。所以 OIDC 定义流程，JWT 是流程产出的凭证格式。OIDC 的 SSO 能成立，是因为 IdP 自己维护了浏览器会话 cookie，各应用跳过去时看到会话就直接发码。

## 对比

| | 服务端 session | OIDC | JWT |
|---|---|---|---|
| 是什么 | 认证实现 | 登录协议 | 令牌格式 |
| 认证状态在哪 | 服务端会话表 | IdP 的 SSO 会话 | token 自身 |
| 客户端持有 | 随机 session id | 授权码，换来的 token | 签名声明 |
| 服务端校验 | 查会话 | 按协议跳转和换票 | 验签，看 iss/aud/exp |
| 撤销 | 删会话，立即生效 | 关 IdP 会话 | 等过期或加机制 |
| 跨系统 | 各系统各一套 | 同一 realm 只登录一次 | 带对应 aud 就能用 |

## IdP 是什么

Identity Provider，身份提供方。负责确认“你是谁”并把身份告诉其他系统的服务。用户在那里登录一次，它校验凭证并签发 token，其他系统信任它的签名。

一条完整链路的四个角色，以本机为例。Claude Code 是客户端，LiteLLM 是另一个客户端，8080 是资源服务器（只验 token，不管登录），Keycloak 是 IdP。身份从 IdP 流向客户端，再从客户端带着 token 访问资源服务器。OIDC 里 IdP 这个角色也叫 OpenID Provider 或 authorization server。有时 IdP 也指存账号的用户目录，比如 LDAP 或 AD，Keycloak 可以把用户库联邦到外部 LDAP，两个概念要分开。

常见 IdP 除了 Keycloak，还有 Okta、Entra ID、Auth0、Google 账号。

## 公钥和私钥

非对称加密。一对密钥在数学上关联，但知道公钥推不出私钥。公钥可以公开，私钥只有持有者知道。

加密方向：任何人用公钥加密，只有私钥能解开。不解决“谁发的”，只解决“别人看不懂”。

签名方向，JWT 用的是这个：私钥持有者对数据做签名运算，任何人都能用公钥验证签名出自那把私钥且数据没被改。

以 RSA 为例。私钥里有个大数 `d`，公钥里有 `e` 和模数 `n`。签名是 `s = m^d mod n`，验证是检查 `s^e mod n` 是否等于原报文。只有知道 `d` 的人能算出正确签名。从公开的 `e` 和 `n` 反推 `d` 要分解巨大整数，以现有算力做不到。安全性建立在数学难题上，算法本身完全公开。ECDSA 和 EdDSA 用椭圆曲线离散对数，密钥更短、验签更快。

对比对称加密。HMAC 的签名和验证用同一个密钥，任何能验证的人也能伪造，所以密钥只能两方共享。非对称的关键优势是验证方拿公钥，验得了、造不了，公钥可以挂在网上给所有人看。代价是运算慢、签名长，token 场景无所谓。

为什么公钥能验证、不能伪造：签名运算需要私钥里的 `d`，验证只需要公开的 `e` 和 `n`。这就是 JWKS 能公开的原因。Keycloak 的私钥存在 realm 里，公钥发布在 `/realms/{realm}/protocol/openid-connect/certs`，`kid` 是每把钥匙的名字，方便轮换时新旧并存。

签名做不到三件事：不保证机密性（payload 明文可读），不防重放（靠 HTTPS 和短有效期），不管撤销（签出就有效到 `exp`）。

## CSRF

跨站请求伪造。用户登录了 8080，浏览器存着 `SESSION` cookie。打开恶意网页，页面里藏一个自动提交的表单往 8080 发 POST。浏览器会按规则自动带上 cookie，服务端看到 cookie 合法就执行了。

防护是 CSRF token。服务端给会话发一个不可预测的令牌，写操作必须放在 `X-CSRF-TOKEN` 头或表单字段里。恶意站点受同源策略限制读不到它，也就伪造不了。Spring Security 默认只校验 POST、PUT、DELETE 这类写操作，GET 不管。管线服务的 `/api/v1/platform/auth/csrf` 就是给前端拿令牌的。

关键区别：CSRF 只对“浏览器自动携带凭证”的认证方式成立。用 `Authorization: Bearer <JWT>` 时，token 是代码显式放进请求头的，浏览器不会自动往别的站点带，恶意页面也拿不到，所以纯 Bearer 的 API 不需要 CSRF。LiteLLM 调 8080 时没有这一层。

## 迁移到 OIDC 后变的是什么

浏览器侧登录流程变成跳 Keycloak，但浏览器还是靠 cookie 保持状态，session 和 CSRF 仍然存在。API 侧换成 Bearer JWT 后不需要 CSRF。

角色来源也要选。放 token 里会有过期窗口内的滞后，用 `sub` 查本地表更实时。管线这种权限经常变的系统适合后者，token 只放身份，权限留在业务库。

## 相关

- [[服务端验签流程与 Spring 配置]]
- [[LiteLLM MCP 接入 Keycloak]]
