# AirAccount 登录插件：完整计划

> 状态：实施中。日期：2026-12-08，2026-12-12 更新（身份源定为 `passport.aastar.io`，代码用 idoris-passport；加里程碑与进度）。
> 分支：`docs/cos72-auth-provider`。
> 这份文档修订 2026-11-13 的几份规划（[COS72_AUTH_PROVIDER_PLAN.md](./COS72_AUTH_PROVIDER_PLAN.md)、[COS72_SDK_COMPONENT.md](./COS72_SDK_COMPONENT.md)、[COS72_BETTER_AUTH_PROVIDER_TASK.md](./COS72_BETTER_AUTH_PROVIDER_TASK.md)、[COS72_DEPENDENCY_BASELINE.md](./COS72_DEPENDENCY_BASELINE.md)）里「谁是身份源」和「插件放哪」两点。Passkey 与 KMS 的绑定规则（[COS72_PASSKEY_KMS.md](./COS72_PASSKEY_KMS.md)）和账户页能力清单不变。

## 目标

开源一套机制，让任何组织的网站像接「用 Google 登录」一样接入 AirAccount。持有 AirAccount 的用户在各网站之间无缝登录，登录后带着账户信息，并能完成创建、恢复、管理、转账、免 Gas 这几项基础操作。

## 已定的决定（2026-12-08）

| # | 决定 |
|---|---|
| 1 | 身份源放在 `aastar.io` 下（Passkey 能直接弹出）。原定 `cos72.aastar.io/passport`；2026-12-12 作者确认改为 **`passport.aastar.io`**，演示站留在 `cos72.aastar.io`，见下节 |
| 2 | 登录只验证 Passkey，不动链上私钥。不沿用「KMS 签随机哈希」的旧登录 |
| 3 | 插件独立发包（暂名 `@aastar/better-auth-airaccount`），不放进 `@aastar/sdk` |
| 4 | 插件经过充分测试后向 Better Auth 上游贡献 |
| 5 | Passport 是 Better Auth 的使用版（发行版），面向社区集成；插件装进 Passport 即得到完整的登录服务 |
| 6 | （2026-12-12）`passport.aastar.io` 用 **idoris-passport**（`iDoris-ai/idoris-passport`，已在 `passport.idoris.ai` 运行）的同一份代码，作为第二个部署（wrangler `env.aastar`，独立 Worker 和 D1）。AirAccount 用开关 `AIRACCOUNT=on` 启用，`passport.idoris.ai` 不开就不受影响。不改 4Seas Passport |

## 分层

```
各组织网站（Cos72 演示站、CoLiving、任何网站）
   │ 标准 OIDC：issuer + client_id。不装 AAStar 的包
   │ 要转账、免 Gas 时：嵌入账户组件，签名在 Passport 主机上的签名窗口完成
   ▼
Passport @ passport.aastar.io（idoris-passport 的第二个部署，身份源）
   ├─ 邮箱验证码 / Google / GitHub（已有，用来建 Passport 用户）
   ├─ airAccount() 插件：AirAccount Passkey 登录、创建、恢复、管理
   └─ 同意页：用户同意后才把钱包地址给网站
   │ fetch
   ▼
AAStar 基础设施：KMS（TEE 里的链上私钥）、中继、Bundler、Paymaster、链
```

### 为什么是 Passport，不是另起一个 Cos72 发行方

Passport（`~/Dev/iDoris-ai/passport`，生产 `https://4seas.xyz/passport`，Better Auth `1.7.28` + Cloudflare Workers + D1）已经有 OIDC 发行方的全部能力：客户登记、同意页、pairwise `sub`、刷新令牌、原生 App、Google / GitHub / 邮箱 / Passkey。它的路线图阶段 3 是钱包绑定和链上门槛，阶段 4 是做成开源组件。再起一个 Cos72 发行方，等于重写一遍 Passport，同一个人还会有两个身份源。

### 域名：独立子域名（建议 `passport.aastar.io`）

浏览器的「源」是协议 + 主机名 + 端口，不含路径。原方案把 Passport 挂在 `cos72.aastar.io/passport`，它和演示站就是同一个源：演示站页面里的任何脚本（一次 XSS 或一个被污染的依赖）都能带着用户的会话调用 `/passport/*`，打开并改写签名窗口的页面，还能自己发起 Passkey 仪式。HttpOnly 只挡读 cookie，挡不住这些。演示站是隧道到本机跑的 Next.js 应用，攻击面远大于身份源应有的。（PR #451 评审 B1）

所以 Passport 用自己的主机名，演示站留在 `cos72.aastar.io`。rpId `aastar.io` 对任何子域名都有效，换主机名不影响 Passkey。issuer 是 `https://passport.aastar.io`。

插件的 `origins` 只写 Passport 这一个源。`aastar.io` 下的任何子域名都能为这些 Passkey 发起断言，所以校验必须精确匹配 Passport 的源，不能放宽到 `*.aastar.io`。测试包括来自兄弟子域名（演示站）的断言被拒。

## Passkey 的 rpId 是 `aastar.io`

AirAccount 的 Passkey 登记在 rpId `aastar.io` 下，KMS 的 TA 写死这个 rpId 的哈希。浏览器只在 `aastar.io` 及其子域名上弹出它。所以：

- `aastar.io` 子域名上的 Passport 可以直接做 Passkey 仪式。
- 其他组织的 Passport（如 `4seas.xyz`）不能直接用这把 Passkey。它们把我们的 Passport 当作一个上游 OIDC 登录方式接进去（Better Auth `genericOAuth`），改的是配置，不装我们的代码。
- WebAuthn Related Origin Requests 能让别的域名直接用 `aastar.io` 的 Passkey（Chrome 128+、Safari 18；Firefox 未确认，名单内域名数量有上限）。只当体验优化，不作为前提。

## `airAccount()` 插件

### 登录：插件自己验证断言，不需要 KMS 签名

注册时浏览器返回的凭据里带有 Passkey 公钥。插件在把凭据转交 KMS `CompleteRegistration` 的同时，自己用 `@simplewebauthn/server` 验证这份注册响应（rpId `aastar.io`、允许的源、KMS 发的 challenge），把公钥、凭据 ID、计数器存进插件表。

以后登录时，插件发 challenge，浏览器在 Passport 的主机上出断言，插件用存下的公钥本地验证，成功就建 Better Auth 会话。整个登录不调用 KMS，也不产生任何链上签名。

| 好处 | 说明 |
|---|---|
| 安全 | 身份源被攻破也拿不到链上签名：它手里没有能让 KMS 签名的东西 |
| 少一个依赖 | 新注册的账户不需要 KMS 增加「只验证」接口 |
| 和 Better Auth 习惯一致 | 跟 `@better-auth/passkey` 一样，公钥存在身份源，区别只是 rpId 固定为 `aastar.io`，且注册同时绑定 KMS 的链上钥匙 |

本仓库之前注册的老账户，Passport 里没有它们的 Passkey 公钥。要么 KMS 提供按凭据只读取公钥的接口，用户确认后导入；要么用户在 Passport 里重新登记一次。这是依赖 D1。

### 和 Passport 规则对齐

| Passport 规则 | 插件做法 |
|---|---|
| Passkey 不能创建账户 | 登记 AirAccount Passkey 要求已有会话：先用邮箱验证码、Google 或 GitHub 进入 Passport。和本仓库现在「先验证邮箱，再做 Passkey」的顺序一致 |
| 钱包是附加项，不按邮箱合并 | 地址挂在当前用户上，一个地址只属于一个用户 |
| 钱包地址要用户同意才给网站 | 插件导出 `airAccountClaims()`，由 Passport 接到 `oauthProvider` 的 `customIdTokenClaims` / `customUserInfoClaims`。只在网站申请 `wallet` scope 且用户同意后给出 `wallet_address`、`chain_id` |

### 端点

| 端点 | 会话 | 作用 | 阶段 |
|---|---|---|---|
| `POST /airaccount/register/options`、`/register/verify` | 必须 | 向选定的 KMS 登记 Passkey，KMS 在 TEE 里生成链上私钥；插件存公钥和 `kmsKeyId` | 一 |
| `POST /airaccount/sign-in/options`、`/sign-in/verify` | 不要 | AirAccount Passkey 登录，建 Better Auth 会话 | 一 |
| `GET /airaccount/status` | 必须 | 有没有 Passkey、有没有链上账户、恢复设置到哪一步 | 一 |
| `POST /airaccount/account/prepare`、`/submit` | 必须 | passkey-at-birth 创建智能账户，经中继代发 | 二 |
| `POST /airaccount/recovery/*` | 视步骤 | 2-of-3 guardian 恢复，经中继代发 | 二 |

### 表 `airAccountPasskey`

| 字段 | 含义 |
|---|---|
| `userId` | Passport 用户 |
| `credentialId`、`publicKey`、`counter`、`transports` | Passkey（rpId `aastar.io`） |
| `kmsEndpoint`、`kmsKeyId` | 哪一台 KMS、哪一把链上钥匙。一把 Passkey 只绑一台 KMS |
| `address`、`chainId` | 智能账户。创建前为空 |
| `createdAt` | |

### 运行环境

Passport 跑在 Cloudflare Workers：调 KMS、中继、RPC 都用 `fetch`；插件只依赖 `better-auth`（peer）、`@simplewebauthn/server`（Better Auth 的 passkey 插件已经间接带着它）；不引入 viem，读链和地址计算放到第二阶段按需加。插件里不放任何链上私钥。

## 登录之后：各网站上的基础操作

登录只把 `sub` 和（同意后的）钱包地址交给网站。每一笔链上操作都要 Passkey 断言，而 Passkey 只在 `aastar.io` 下弹出，所以分两半：

| 部分 | 在哪 | 做什么 |
|---|---|---|
| 账户组件 | 网站页面里（`@aastar/sdk/account` 的组件） | 地址、余额、社区代币、记录；组装 UserOperation，选 Paymaster |
| 签名窗口 | Passport 主机上的弹窗（优先弹窗，iframe 只作备选） | 自己解码 UserOperation（目标、金额、calldata、chainId、EntryPoint、Paymaster）再显示，不显示网站传来的文字；`postMessage` 双向校验源；弹 Passkey，把断言交给 KMS 签名，结果回给网站 |

| 基础操作 | 在哪完成 | 依赖 |
|---|---|---|
| 登录 | Passport 登录页 | 插件阶段一 |
| 创建账户 | Passport `/account` | 中继（D2） |
| 恢复（2-of-3） | Passport `/account` + guardian 签名页 | 中继（D2）；SDK `RecoveryService` 只编码 calldata |
| 管理（档位、限额、guardian、换 Passkey） | Passport `/account` | 签名窗口 |
| 转账 | 网站账户组件 → 签名窗口 | Bundler |
| 免 Gas | 同上，组件选 Paymaster | 社区 Paymaster 和积分；失败要说清是余额、存款、档位还是授权 |

## 上游变化（2026-12-08 核对）

| 项 | 状态 |
|---|---|
| Better Auth | npm `latest` `1.7.30`（2026-12-07），`main` `c619e441`。两个 Passport 都锁 npm 精确版本（4Seas `1.7.28`、iDoris `1.7.29`）。插件开发锁 `1.7.28`，peer 范围 `>=1.7.28 <1.8` |
| `@aastar/sdk` | npm `latest` `0.45.0`，`rc` `0.46.0-rc.2`（= `origin/main` `753fd52b` 的版本号）。本仓库仍是 `^0.43.0`。0.43→0.46 子路径没变，Sepolia AirAccount 地址换了 v0.28 → v0.31 → v0.33 三代 |
| SDK 缺口 | KMS 没有只验证的接口；没有中继客户端，`createAccountWithPasskey` 要调用方给有资金的 `deployerWallet`；`@aastar/sdk/kms` 静态引入 `node:crypto`，浏览器构建门禁不覆盖它；没有账户 UI 组件 |
| Better Auth 贡献规则 | 新功能先开 feature request 讨论，未经讨论的功能 PR 可能直接关闭。社区插件自行发包，可以提 PR 进文档的社区插件列表 |

## 向 Better Auth 上游贡献

1. 独立包发布，带完整测试（用 Better Auth 的 `getTestInstance`）。
2. 提 PR 把它加进文档的社区插件列表（`docs/content/docs/plugins/community-plugins.mdx`）：写明包、仓库、文档、维护者、支持的 Better Auth 版本、测试。
3. 有真实使用之后，开 feature request，提议把「rpId 外置、公钥绑定外部 KMS 的 Passkey」作为通用能力：可能是给 `@better-auth/passkey` 加扩展点，而不是收一个 AirAccount 专用插件。是否接受由 Better Auth 维护者决定。

## 怎样把我们加成「登录方式」

网站接入有两条路，都不需要等 Better Auth 官方收录：

| 网站是 | 怎么接 | 我们提供 |
|---|---|---|
| 自己的 Better Auth | `genericOAuth` 插件加一项 provider | 包里导出 `airAccountProvider({ clientId, clientSecret })`，返回填好 issuer、发现地址、scope、按钮名的 `genericOAuth` 配置，一行接上；客户端组件提供「用 AirAccount 登录」按钮 |
| 其他技术栈 | 任意 OIDC 库，填 issuer + client_id | 接入说明 |
| 别的 Passport 部署（如 `4seas.xyz`） | 同第一行，把我们的 Passport 当上游登录方式（联邦） | 同上 |

官方收录之后，第一行变成 Better Auth 自带的 provider（`genericOAuth` 的内置 helper，或 `socialProviders` 里的一项），网站不再需要装我们的包。

## 里程碑与进度

| 里程碑 | 内容 | 完成的样子 | 状态（2026-12-12） | 卡在 |
|---|---|---|---|---|
| M0 计划 | 本文档 | 作者认可 | PR #451，主机名已定 `passport.aastar.io` | 评审通过 |
| M1 插件 alpha | `airAccount()`：Passkey 登记（绑定 KMS）、登录、状态、钱包 claim；本地演示页 | 作者在本地用 Touch ID 走通「注册 → 绑定 → 退出 → Passkey 登录」 | 代码完成，52 项测试，两轮 Codex 评审的问题已修；0.1.0-alpha.0 本地包和演示页在做 | — |
| M2 OIDC 接入演示（本地） | idoris-passport 本地（wrangler + 本地 D1）装插件，`AIRACCOUNT=on` 开关启用；登录页按钮、`/airaccount` 绑定页；`wallet` scope；`airAccountProvider()` helper（插件包 `./provider`）；一个演示社区站用 `genericOAuth` 登录；单元测试 + 浏览器 E2E | 本地两个站：接入站点「用 AirAccount 登录」→ Passport → 回到接入站带着 `sub` 和（同意后的）钱包地址 | 进行中（2026-12-12） | idoris-passport 分支 `feat/airaccount` 开 PR 前需 npm 包可装（D4） |
| M3 测试环境上线 | idoris-passport 以 `env.aastar` 部署到 `passport.aastar.io`，接真 KMS；GitHub 仓库 + npm alpha；演示站登记为 OIDC 客户端 | 线上真 Passkey 登录，演示站接入 | 未开始 | D3、D4 |
| M4 账户操作 | 插件阶段二：创建、恢复（经中继）；Passport `/account` 的 AirAccount 一块；签名窗口 + 账户组件（基于 `@aastar/sdk`）：转账、免 Gas、管理 | 新用户在 Passport 建号、设 guardian、恢复；接入站嵌组件转账和免 Gas | 未开始 | D2 中继 |
| M5 社区接入 | 接入说明、接入模板；第一个外部组织（如 4Seas）接上 | 几分钟接上 | 未开始 | M3 |
| M6 上游 | ①社区插件列表 PR；②feature request；③把 AirAccount 作为 provider 加进 Better Auth（`genericOAuth` 内置 helper 或 `socialProviders`） | 官方发行版里能选 AirAccount | 未开始 | M3 稳定 + 作者同意；③要维护者先同意 feature request（D6） |

## 依赖

| # | 依赖 | 卡住哪一步 | 谁能解 |
|---|---|---|---|
| D1 | KMS 按凭据只读返回 Passkey 公钥（只为导入老账户） | 老账户迁入；新账户不受影响 | AirAccount KMS |
| D2 | 中继服务：建号、`executeRecovery` 代发，Passport 不持有私钥 | M4 | AAStar（`docs/RELAY_SERVICE_PROPOSAL.md`） |
| D3 | Cloudflare：`passport.aastar.io` 的 DNS 和 Worker 路由、D1、Worker secret（`BETTER_AUTH_SECRET`、KMS API key）；`cos72.aastar.io` 演示站源站恢复 | M3 | 作者 |
| D4 | 新 GitHub 仓库（例如 `AAStarCommunity/better-auth-airaccount`）和 npm `@aastar` 发布权限 | M3（对外发布） | 作者 |
| D5 | ~~Passport 登录页加按钮要 zuchiangmai 接受 PR~~：改用我们自己的 idoris-passport，不再需要（2026-12-12） | — | — |
| D6 | Better Auth 维护者对 feature request 的回应 | 上游收录 | Better Auth |

## 对 11-13 文档的影响

- `cos72()` 站点侧插件和「Cos72 自己做 OIDC 发行方」被本文取代：发行方是 Passport，网站用标准 OIDC 或 `genericOAuth`。
- 登录组件不再放进 `@aastar/sdk/auth`，改为独立包。
- Better Auth 锁定从「git SHA」改为「和 Passport 相同的 npm 精确版本」。
- 「用户凭证是 Passkey、Google、GitHub，没有密码」「一把 Passkey 只绑一台 KMS」「创建要中继」「账户页能力清单」保持不变。
