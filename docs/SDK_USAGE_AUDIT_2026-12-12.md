# 链上与基础设施交互是否都经 AAStar SDK：审计（2026-12-12）

> 原则（作者 2026-12-12）：产品与链、KMS、Bundler、Paymaster 的交互都经 `@aastar/sdk`。SDK 负责封装变化，我们只使用；缺能力就给 aastar-sdk 提 issue。
> 方法：Codex 只读静态审计，对照 YAA 锁文件里的 `@aastar/sdk` 0.43.0 和 SDK `origin/main` `753fd52b`。没有执行任何链上操作。表里的 SDK 能力不一定都在 0.43.0 里。

## 结论

**没有全部做到。** 主流程（转账、Bundler 提交、Paymaster 数据、BLS 聚合签名）走 SDK；以下几处直接调链或直连基础设施。

## YAA 的直接交互

| 严重度 | 位置 | 做了什么 | SDK 里有没有 | 处理 |
|---|---|---|---|---|
| 高 | `aastar/src/guardian/guardian.service.ts`（43–757 多处，发交易在 496） | 自建 RPC + relayer wallet + 手写 ABI，读恢复提案、guardian、nonce，发 `executeRecovery`、`proposeRecoveryWithSig` | 有：`/core` `airAccountExtensionActions`、`/kms` `RecoveryService`、`/account` `createEOAWalletClient` | 改用 SDK |
| 高 | `aastar-frontend/app/kms-api/[...path]/route.ts:68`、`lib/yaaa.ts` | Next 服务端带 `x-api-key` 直连 KMS，没禁止重定向 | 端点有（`/kms` `KmsManager`），传输策略缺 | SDK issue C1 |
| 高 | `aastar-frontend/contexts/TaskContext.tsx`（263–454）、`tasks/create/page.tsx`、`task-escrow-abi.ts` | 手写 ABI 跑 TaskEscrow 全流程 | 没有 | SDK issue C2 |
| 高 | `WritePanel.tsx:150` → `governanceWrite.ts:127–139` | 浏览器钱包直接写 `setSlashPolicyAdmin` | 部分：`/core` `encodeSetSlashPolicyAdmin`、`/admin` `SlashGovernance` | 改用 SDK；首次交接要保留当前管理员为发送者 |
| 中 | `operator.service.ts:91–153` | 手写 ABI 读 SuperPaymaster `operators`、工厂 | 有：`superPaymasterActions`、`paymasterFactoryActions` | 改用；`op[1]` 含义与 SDK 不同，先核对部署代际 |
| 中 | `paymaster.service.ts:129–193` | 硬编码 v0.6 EntryPoint、手写 `handleOps` ABI | 有：`ENTRYPOINT_ADDRESSES`、`ENTRYPOINT_ABI_*` | 改用 |
| 中 | `sale.service.ts`、`user-token.service.ts`、`governance.ts`、`guard/tier-*` 页面 | 手写 ABI 读销售、ERC-20、slash/timelock、策略与档位 | 大多有（`TokenSaleClient`、`tokenActions`、`aggregatorActions`、`policyRegistryActions`、`GuardChecker`） | 改用 |
| 中 | `user-nft.service.ts` | 手写 ERC-721/1155 ABI | 没有 | SDK issue C3 |
| 中 | `nodeOnboarding.ts:179–183` | 直接 GET DVT `/identity/{nodeId}` | 没有 | SDK issue C4 |
| 中 | `tasks/create` → `x402-client.ts` | 自己处理 402、签 EIP-3009 | 有：`/x402` `X402Client` | 核对支付头编码后改用 |
| 中 | `admin.service.ts:195–214` | 手写 `getStats()` | 未确认 | 先核对合约版本 |
| 低 | `token.service.ts`、`tier-profiles.ts` | 硬编码代币地址 | Sepolia 部分有（`getLaunchSaleAddresses`） | Sepolia 改用；Optimism 六项未确认 |
| 低 | 各 service 自建 public/wallet client、`ethereum.service.ts:67–79` 无效探测 | — | `createAAStarPublicClient` | 改用；删无效探测；保留 RPC 实测 chainId 校验 |

浏览器注入钱包（请求账户、切链、签消息）属连接层，SDK 有无等价导出未确认。测试夹具与运维脚本单列，不计入。

## better-auth-airaccount 插件

插件第一阶段不碰链，登录用本地保存的公钥验证。但它直接调 KMS `/BeginRegistration`、`/CompleteRegistration`。SDK 有 `KmsManager.beginRegistration/completeRegistration`（`@aastar/sdk/kms`），现在不宜直接替换，阻碍：

1. 不能注入 fetch（测试、Cloudflare Workers）。
2. 不能按请求转发 Origin（KMS 按 Origin 推 rpId）。
3. 不能禁止重定向（API key 可能随 3xx 发往别处）。
4. `Options` 类型是 DOM 类型，不是 JSON 线缆类型。
5. Workers 兼容性和体积未实测（顶层 `node:crypto`、viem；包解包 33.7 MB）。

SDK 补上 C1 之后，插件改为依赖 `@aastar/sdk`。

## 给 aastar-sdk 的 issue 草稿（未发出，等作者同意）

**C1. Expose a fetch-based KMS registration client with per-request Origin and fail-closed redirects**
Better Auth calls `BeginRegistration` and `CompleteRegistration` directly to keep its injected fetch, validated Origin and redirect policy. Expose both ceremonies through a public SDK entry with an injectable Fetch-compatible transport, a per-call Origin and JSON WebAuthn types. Reject redirects before a credentialed request can reach a second destination. Keep the existing `KmsManager` API. Test with a fake fetch and a Workers runtime, and report the Worker bundle size.

**C2. Expose TaskEscrow read and write actions for the YAA task lifecycle**
YAA keeps its own ABI and submits creation, acceptance, submission, approval, finalization, cancellation and receipt-link transactions itself. Publish the canonical ABI and typed actions, including `createTaskWithPermit`, task lookup, community/taskor indexes, `TaskCreated` discovery and linked receipts. Preserve the caller's wallet, chain and spender.

**C3. Add collection-agnostic ERC-721 and ERC-1155 ownership and metadata reads**
YAA duplicates ERC-721/1155 ABIs for user-supplied collections. Expose typed ownership, balance and token URI reads, and return an explicit unknown standard when detection is inconclusive (a failed `name()` currently falls through to ERC-1155). Leave off-chain metadata fetching to the app.

**C4. Expose the DVT node identity lookup used after operator onboarding**
After `onboardDvtNode`, YAA performs its own `GET /identity/{nodeId}`. Add an operator SDK method taking the DVT endpoint and node ID with a typed response, distinguishing a missing identity from an unavailable node.
