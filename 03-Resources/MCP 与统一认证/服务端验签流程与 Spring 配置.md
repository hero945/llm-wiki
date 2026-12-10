---
tags:
  - 认证
  - JWT
  - Spring
  - Keycloak
created: 2026-12-11
status: 已沉淀
---

# 服务端验签流程与 Spring 配置

## Keycloak 只在两个时刻出现

签发 token 的时候，以及服务端来取公钥的时候。请求打到业务服务之后，Keycloak 不再参与。

以 LiteLLM 调管线服务为例。Keycloak 用服务账号签一个 token，`iss` 是 `http://localhost:8180/realms/ridgeline`，`aud` 是 `pipeline-api`，`exp` 是五分钟后。LiteLLM 把它放进 `Authorization: Bearer ...` 发给 8080。从 8080 收到请求开始，全是本地计算。

## 完整验证链路

1. `BearerTokenAuthenticationFilter` 从请求头取出 token，交给 `JwtAuthenticationProvider`。
2. `JwtDecoder` 拆 token，base64url 解码 header 和 payload，读 `alg` 和 `kid`。
3. 去公钥缓存找 `kid`，找不到就拉一次 JWKS。用公钥和 `alg` 验签，签名不对直接拒绝。
4. 校验声明。`iss` 等于配置的发行者，`aud` 包含自己，`exp` 没到，`nbf` 已到，默认允许几十秒时钟偏差。
5. 构造 `JwtAuthenticationToken`，里面带 `sub`、`aud`、角色或 scope。`JwtAuthenticationConverter` 把 scope 映射成 Spring 的 authorities。
6. `AuthorizationFilter` 判断路径权限，或者方法上的 `@PreAuthorize` 判断权限。通过才进业务代码。

失败状态要分清。没带 token 或 token 无效返回 401，意思是“不知道你是谁”。token 有效但权限不够返回 403，意思是“知道你是谁，但你不能做这个”。审计里这两种语义不同。

## 运行时细节

公钥会缓存，时长看 JWKS 响应的 `Cache-Control`。所以 Keycloak 短时间挂掉，验签照常工作。但 Keycloak 轮换密钥而缓存又过期时，新 token 会因找不到 `kid` 失败，这个场景要能被监控到。

必须固定允许的算法，不能信任 header 里的 `alg`。否则有人可以伪造 `alg: none`，或者用公钥当 HMAC 密钥签 `HS256` 来骗过验证，这是 JWT 最典型的两个漏洞。

默认 token 是 JWT 时走本地验证。如果 Keycloak 配成不透明 token，服务端每次都要去调 introspection，Keycloak 回到关键路径，变成有状态加每次往返。Keycloak 默认签 JWT，走前者。

## Spring Boot 配置

校验发行者。

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8180/realms/ridgeline
```

重要提醒，Spring 默认只校验 `iss` 和 `exp`，不校验 `aud`。只配置 issuer 的话，同一 realm 里其他客户端的 token 也能进来。要显式加 audience 校验器。

```java
JwtClaimValidator<List<String>> audience =
    new JwtClaimValidator<>("aud", aud -> aud != null && aud.contains("pipeline-api"));

OAuth2TokenValidator<Jwt> validator = new DelegatingOAuth2TokenValidator<>(
    JwtValidators.createDefaultWithIssuer(issuer),
    audience);

JwtDecoder decoder = NimbusJwtDecoder
    .withJwkSetUri(issuer + "/protocol/openid-connect/certs")
    .build();
((NimbusJwtDecoder) decoder).setJwtValidator(validator);
```

之后在 `SecurityFilterChain` 里写 `.oauth2ResourceServer(oauth2 -> oauth2.jwt())`，请求带 `Authorization: Bearer <token>` 就自动完成验签。用 `.requestMatchers("/api/**").authenticated()` 控制哪些路径要 token。需要权限粒度时，从 `JwtAuthenticationToken` 拿 `sub`，查本地账号和角色，转成 authorities。

## 验签不等于用户还有效

账号被停用、token 被撤销，在过期前服务端看不出来。只能靠短有效期，或者上 introspection、backchannel logout 这类机制补。

client_credentials 的 token 验法完全一样，它的 `sub` 是服务账号，没有真实用户。要区分用户就得走 token exchange，让 token 带上用户身份。

## 相关

- [[认证基础：Session、JWT 与 OIDC]]
- [[LiteLLM MCP 接入 Keycloak]]
