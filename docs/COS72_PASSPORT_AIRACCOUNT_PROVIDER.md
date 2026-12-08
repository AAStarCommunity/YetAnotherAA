# AirAccount 登录方式：作为 Passport（Better Auth）的插件

> 状态：设计方向，待作者确认。日期：2026-12-08。
> 分支：`docs/cos72-auth-provider`。
> 这份文档修订 2026-11-13 的几份规划（[COS72_AUTH_PROVIDER_PLAN.md](./COS72_AUTH_PROVIDER_PLAN.md)、[COS72_SDK_COMPONENT.md](./COS72_SDK_COMPONENT.md)、[COS72_BETTER_AUTH_PROVIDER_TASK.md](./COS72_BETTER_AUTH_PROVIDER_TASK.md)、[COS72_DEPENDENCY_BASELINE.md](./COS72_DEPENDENCY_BASELINE.md)）里「谁是身份源」这一点。Passkey 与 KMS 的绑定规则（[COS72_PASSKEY_KMS.md](./COS72_PASSKEY_KMS.md)）不变。

## 一句话

身份源用 Passport：它已经是跑在 Better Auth 上的 OIDC 服务。AAStar 不再另起一个 Cos72 发行方，而是给 Better Auth 写一个服务端插件 `airAccount()`。装进 Passport 之后，登录页多出「用 AirAccount 登录」，并且能在 Passport 里创建和恢复去中心化账户。接入的网站照旧走标准 OIDC，不装任何 AAStar 的包。Cos72 是「Passport + airAccount 插件 + 账户页」这一套的 Pro 部署，本仓库的前端是接入它的演示站。

## 自 2026-11-13 以来变了什么

| 项 | 11-13 文档里写的 | 2026-12-08 看到的 |
|---|---|---|
| Passport | 未提 | `~/Dev/iDoris-ai/passport`（= `4Seas/passport`，远程 `zuchiangmai/passport`，`main` 为 `e1874c7`，生产 `https://4seas.xyz/passport`）：Better Auth `1.7.28` + Cloudflare Workers + D1。已有邮箱验证码、Google、GitHub、Passkey、`oauthProvider`（OIDC、PKCE、public / pairwise `sub`）、原生 App 客户端、答题门。`~/Dev/iDoris-ai/idoris-passport` 是去掉 4Seas 专有逻辑的精简版（Better Auth `1.7.29`，`passport.idoris.ai`） |
| Passport 路线图 | — | `4Seas/passport/docs/roadmap.md`：阶段 1 标准 OIDC 接入 → 阶段 2 登录方式可配置 → 阶段 3 钱包绑定（`siwe`）和链上门槛 → 阶段 4 做成开源组件 → 阶段 5 公共服务。已定：同一已验证邮箱即同一人；Passkey 不能创建账户，只能加到已登录账户；钱包是附加项，不按邮箱合并；钱包地址要用户同意才给网站 |
| Better Auth | 打算锁 `main` 的 git SHA `0a014aef…` | npm `latest` 为 `1.7.30`（2026-12-07），`main` 顶端 `c619e441`。两个 Passport 都锁 **npm 精确版本**，没有锁 git SHA。插件应跟 Passport 锁同一个精确版本，而不是另锁一个 SHA |
| `@aastar/sdk` | 本仓库 `^0.43.0` | npm `latest` `0.45.0`，`rc` `0.46.0-rc.2`（= `origin/main` `753fd52b` 的版本号）。导出仍无 `./auth`。账户创建的中继部署在 `packages/airaccount/src/server/services/account-manager.ts`，需要调用方给出有资金的 `deployerWallet` |
| `siwe` | 未提 | Better Auth 自带 `siwe` 插件（建 `walletAddress` 表，`verifyMessage` 支持 `eip191` / `eip1271`）。Passport 阶段 3 计划用它绑定 EOA 钱包 |

## 为什么改：身份源不该是两个

11-13 的方案是 Cos72 自己做 OIDC 发行方，再在 SDK 里给网站一个 `cos72()` 客户端插件。Passport 已经把「发行方」这层做完了：客户登记、同意页、pairwise `sub`、刷新令牌、原生 App、Google / GitHub / 邮箱 / Passkey。再做一个 Cos72 发行方等于重写一遍 Passport，而且同一个人会有两个身份源。

所以分层改成：

```
接入网站（Cos72 演示站、CoLiving、任何 Better Auth 或普通 OIDC 网站）
   │ 标准 OIDC：issuer + client_id，存 sub。不装 AAStar 的包
   ▼
Passport（Better Auth 服务，身份源）
   ├─ 邮箱验证码 / Google / GitHub / Passkey（已有）
   ├─ airAccount()   ← 本设计：去中心化账户的登录、创建、恢复
   └─ 门槛：答题、链上持有（阶段 3）
   │ fetch
   ▼
AAStar 基础设施：KMS（TEE 私钥）、中继、Bundler、Paymaster、链
```

网站侧零 AAStar 依赖，这是「像 Google 登录一样」能成立的前提。如果网站本身也用 Better Auth，它用 `genericOAuth({ discoveryUrl })` 把 Passport 接成一个登录方式，`account` 表多一行，业务表不动。11-13 文档里「已有 Better Auth 的站不改业务表」这条结论保留，只是插件从 `cos72()` 换成 Better Auth 自带的 `genericOAuth`。

## 最难的约束：Passkey 的 rpId 是 `aastar.io`

AirAccount 的 Passkey 登记在 rpId `aastar.io` 下（KMS TA 按这个 rpId 校验，见 [COS72_PASSKEY_KMS.md](./COS72_PASSKEY_KMS.md)）。浏览器只在 `aastar.io` 或它的子域名上才肯用这把 Passkey。4Seas Passport 在 `4seas.xyz`，它自带的 `passkey()` 插件也用自己的域名当 rpId。所以 airAccount 不能直接装进 `4seas.xyz` 的 Passport 就用。

三种做法：

| 做法 | 怎么做 | 代价 |
|---|---|---|
| **A. 在 aastar.io 下部署 Passport（推荐）** | Cos72 Pro 部署放在例如 `id.aastar.io`，装 `airAccount()`。rpId 天然是 `aastar.io` | 多运营一个 Passport 部署（Worker + D1）。这正是 Passport 路线图阶段 4「自己部署」的用法 |
| **B. 联邦** | 4Seas Passport 用 `genericOAuth` 把 `id.aastar.io` 接成一个上游登录方式（按钮「用 AirAccount 登录」）。仪式在 `id.aastar.io` 上完成 | 4Seas 那边是配置改动，不用装我们的代码。用户多跳一次 |
| C. Related Origin Requests | `https://aastar.io/.well-known/webauthn` 列出 `https://4seas.xyz` 等源，允许别的域名直接用 `aastar.io` 的 Passkey | Chrome 128+、Safari 18 支持；Firefox 有说法 152 起支持，但没找到 Mozilla 官方说明。名单里的可注册域名数量有上限，做不成开放生态。只适合作为体验优化 |

建议 A 做主路径，B 作为「别的 Passport 部署怎么接 AirAccount」的标准答案。C 不作为前提。

## `airAccount()` 插件

放在 `@aastar/sdk` 的新子路径（暂名 `@aastar/sdk/better-auth`），一个服务端插件加一个客户端插件，写法照 Passport 的 `src/quiz/plugin.ts`：`createAuthEndpoint` + `sessionMiddleware`，独立的表，开关关着时不注册、不读表。

```ts
// Passport 的 src/auth.ts
import { airAccount } from "@aastar/sdk/better-auth";

plugins: [
  // …已有插件
  airAccount({
    rpId: "aastar.io",
    kms: { endpoint: env.AIRACCOUNT_KMS_URL ?? "https://kms.aastar.io", apiKey: env.AIRACCOUNT_KMS_KEY },
    chainId: 11155111,
    relay: { url: env.AIRACCOUNT_RELAY_URL },   // 账户部署和恢复的代发，Passport 不持有私钥
  }),
]
```

### 和 Passport 已定规则的对齐

| Passport 规则 | airAccount 的做法 |
|---|---|
| Passkey 不能创建账户 | 创建 AirAccount 要求已有会话：先用邮箱验证码 / Google / GitHub 进 Passport，再在已登录状态下创建。这和本仓库现在的注册顺序一致（先验证邮箱，再做 Passkey 和钱包） |
| 钱包是附加项，不按邮箱合并 | AirAccount 地址挂在当前 `user` 上。一个地址只属于一个用户 |
| 钱包地址要用户同意才给网站 | 新增 scope `wallet`。同意页列出后，才通过 `customIdTokenClaims` / `customUserInfoClaims`（`@better-auth/oauth-provider` 1.7 已有这两个选项）给出 `wallet_address`、`chain_id`。不申请就没有 |
| 门槛在发授权码之前检查 | 阶段 3 的链上门槛读用户绑定的全部钱包，AirAccount 地址算其中一个 |

### 端点

| 端点 | 会话 | 作用 |
|---|---|---|
| `POST /airaccount/register/begin`、`/complete` | 必须 | 向选定的 KMS 登记 Passkey，KMS 在 TEE 里生成链上私钥。写入 `airAccount` 表 |
| `POST /airaccount/account/prepare`、`/submit` | 必须 | passkey-at-birth 创建智能账户：prepare 算地址和摘要，浏览器出断言，submit 交给中继代发 |
| `POST /airaccount/sign-in/begin`、`/complete` | 不要 | 用 AirAccount 的 Passkey 登录。按 `credentialId` 找到用户和那台 KMS，由 KMS 核对断言，成功后建 Better Auth 会话，`account` 行为 `providerId = "airaccount"` |
| `GET /airaccount/status` | 必须 | 有没有 Passkey、有没有链上账户、恢复设置到哪一步。账户页和登录页按它决定显示「创建」还是「登录」 |
| `POST /airaccount/recovery/*` | 视步骤 | 2-of-3 guardian 恢复：发起、guardian 签、执行。执行由中继代发 |

### 表

插件自带 schema，Passport 加一条 migration：

| 字段 | 含义 |
|---|---|
| `userId` | Passport 用户 |
| `credentialId` | Passkey 凭据 ID（公钥不在这里，在 KMS） |
| `kmsEndpoint`、`kmsKeyId` | 哪一台 KMS、哪一把钥匙。一把 Passkey 只绑一台 KMS |
| `address`、`chainId` | 智能账户地址。没创建前为空 |
| `createdAt` | |

Passport 自己的 `passkey` 表存的是 `4seas.xyz` 的 Passkey 公钥。AirAccount 的 Passkey 公钥在 KMS，不写进这张表，两者互不干扰。

### 登录必须和签名分开（安全要点）

本仓库现在的 Passkey 登录（`aastar/src/auth/auth.service.ts` 的 `generateLoginChallenge` / `verifyKmsLogin`）是：后端随机出一个 32 字节 `loginHash`，让 KMS 用**账户的链上 owner 私钥**对它签名，再恢复地址比对。挪到 Passport 里不能照搬：

- 签的是裸 32 字节哈希。身份源如果被攻破，可以把一笔真实的 `userOpHash` 冒充成 `loginHash`，用户以为在登录，实际授权了一笔交易。Tier 1 账户只要 owner 签名就能花钱。
- 身份源从此变成能拿到链上签名的地方，违背「登录只证明你是谁」。

要求：登录只核对 Passkey 断言，不动链上私钥。优先用 KMS 的通用认证仪式（SDK 里 `KmsManager.beginAuthentication` 已有 `purpose="authentication"` 这一类用法，见 `packages/airaccount/src/server/services/kms-session-service.ts`），由 KMS 回答「这把凭据的断言有效」而不产生链上签名。如果 KMS 目前没有只验证、不签名的接口，需要先在 AirAccount 侧补一个，或者至少让登录签的是带域分隔的 EIP-712 「登录」消息，账户合约不会把它当成 UserOp 签名接受。这一条在插件开工前要和 AirAccount 确认。

### 运行环境

Passport 跑在 Cloudflare Workers：

- 调 KMS、中继、RPC 都是 `fetch`，可以。
- 现有 Passport 依赖里没有 viem。插件只在需要时引入 viem 的子模块（地址计算、读链），注意 Worker 体积上限。
- **Passport 里不放任何链上私钥**。本仓库今天用 `ETH_PRIVATE_KEY` 代发账户部署和 `executeRecovery`，SDK 的 `createAccountWithPasskey` 也要一个有资金的 `deployerWallet`。插件只调用中继服务（`docs/RELAY_SERVICE_PROPOSAL.md`），中继不做好，「创建」和「恢复」就不能上线，只能先上「已有账户的登录」。

### 和 `siwe` 的关系

Passport 阶段 3 用 `siwe` 绑定 EOA 钱包。AirAccount 是合约账户，`siwe` 的 `eip1271` 校验要账户实现 ERC-1271 `isValidSignature`；AirAccount 对外的 owner 校验是 `isValidOwnerAuth`（selector `0xa0cf00cf`，刻意不用 `0x1626ba7e`）。所以不把 AirAccount 塞进 `siwe`，两者并存：`siwe` 管外部 EOA，`airAccount` 管我们创建的账户。门槛检查读两边的地址。

## 登录之后：在任何网站上用账户

登录只把 `sub` 和（同意后的）`wallet_address` 交给网站。转账、Gasless 这些操作每一笔都要 Passkey 断言，而这把 Passkey 只能在 `aastar.io` 下弹出。所以操作分两半：

| 部分 | 放在哪 | 做什么 |
|---|---|---|
| 账户组件 | 网站页面里，`@aastar/sdk/account` 的组件 | 显示地址、余额、社区代币、记录；组装 UserOperation，选 Paymaster |
| 签名窗口 | `id.aastar.io` 上的弹窗（或允许 `publickey-credentials-get` 的 iframe） | 显示这笔要签什么，弹 Passkey，把断言交给 KMS 签名，再把结果回给网站 |

网站拿不到 Passkey，也拿不到私钥，和「用 Google 登录」只拿到结果是同一个道理。创建、恢复、换 KMS 这些低频操作直接放在 Passport 的 `/account` 页（它已有 Passkey 管理），网站只放链接。

| 基础操作 | 在哪完成 | 依赖 |
|---|---|---|
| 登录 | Passport 登录页 | KMS 只验证不签名的接口 |
| 创建账户 | Passport `/account` | 中继代发（Passport 不放私钥） |
| 恢复（2-of-3） | Passport `/account` + guardian 签名页 | SDK 的 `RecoveryService` 只编码 calldata，执行要中继 |
| 管理（档位、限额、guardian、换 Passkey） | Passport `/account` | 每次改动走签名窗口 |
| 转账 | 网站里的账户组件 → 签名窗口 | Bundler |
| Gasless | 同上，组件选 Paymaster | 社区的 Paymaster 和积分；失败要说清是余额、存款、档位还是授权 |

SDK 现状（`origin/main` `753fd52b`）：KMS 有 `beginRegistration` / `completeRegistration` / `beginAuthentication` / `signHashWithWebAuthn`，没有只验证的 `completeAuthentication`；没有中继客户端，`createAccountWithPasskey` 要调用方给有资金的 `deployerWallet`；`@aastar/sdk/kms` 静态引入 `node:crypto`，浏览器构建门禁不覆盖它；React 导出只有信誉面板，没有账户组件。这四处是要补的。

## Cos72 是什么

| 角色 | 是什么 |
|---|---|
| Cos72 Pro 部署 | 一个 Passport 部署（建议 `id.aastar.io`），开启 `airAccount()`，社区可以配置自己的 KMS 地址。对网站就是一个 OIDC 发行方 |
| Cos72 演示站 | 本仓库的 `aastar-frontend`，降成接入方：用 OIDC 登录 Cos72 Pro，拿到 `sub` 和（同意后的）钱包地址，再用 `@aastar/sdk/account` 展示账户页 |
| 本仓库的 Nest 后端 | 过渡期保留现有登录。演示站切到 OIDC 后，`auth/` 的 OTP、KMS 登录、JWT 逐步退役 |

## 关键步骤

| 步 | 做什么 | 完成的样子 | 仓库 |
|---|---|---|---|
| 1 | 补基础：KMS 只验证不签名的登录接口；中继服务（建号、恢复代发） | 登录不产生链上签名；建号不需要应用持有私钥 | AirAccount KMS、中继 |
| 2 | 写 `airAccount()` Better Auth 插件（登录、状态、创建、恢复）并开源 | 任何 Better Auth 服务加一行插件就有「用 AirAccount 登录」 | aastar-sdk |
| 3 | 在 `id.aastar.io` 部署一份 Passport + 插件，作为 Cos72 Pro 身份源 | 标准 OIDC 发现文档可用；`wallet` scope 同意后给出地址 | Passport 自部署（不改其源码） |
| 4 | 签名窗口 + 账户组件：转账、Gasless、管理 | 网站嵌入组件即可转账和免 Gas，Passkey 只在 `aastar.io` 弹出 | aastar-sdk、`id.aastar.io` |
| 5 | Cos72 演示站改用 OIDC 登录 + 账户组件，走通整条链路 | 新站只配 `issuer` 和 `client_id`；注册、再次登录、建号、转账、Gasless、恢复都能点通 | 本仓库 |
| 6 | 接入其他组织：Better Auth 网站用 `genericOAuth`，其他网站用任意 OIDC 库；别的 Passport 部署（如 4Seas）用联邦 | 一份接入说明，几分钟接上 | 各网站配置 |

1 是 2 到 6 的前提：没有只验证的接口就不能安全登录，没有中继就不能建号和恢复。只做「已有账户的登录」可以先于中继上线。

## 需要作者定的事

1. Cos72 Pro 部署的域名：`id.aastar.io`、`account.aastar.io`，还是别的（必须在 `aastar.io` 下）。
2. 别的 Passport 接 AirAccount 走联邦（B），还是要做 Related Origin Requests（C）。
3. 登录是否允许暂时沿用「KMS 签随机哈希」直到只验证接口出来。建议不允许，原因见上面的安全要点。
4. 插件放 `@aastar/sdk` 的子路径，还是单独发一个包（例如 `@aastar/better-auth`）。子路径要跟 SDK 的发版节奏走；单独发包更容易对齐 Better Auth 的精确版本。

## 对 11-13 文档的影响

- `cos72()` 站点侧插件和「Cos72 自己做 OIDC 发行方」被本文取代：发行方是 Passport，网站用标准 OIDC 或 `genericOAuth`。
- Better Auth 锁定从「git SHA」改为「和 Passport 相同的 npm 精确版本」。
- 「用户凭证是 Passkey、Google、GitHub，没有密码」「一把 Passkey 只绑一台 KMS」「创建要中继」「账户页的能力清单」保持不变。
