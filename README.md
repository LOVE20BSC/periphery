# periphery

依赖 LOVE20 协议**已部署合约**的外围合约。本仓的定位是「可随时替换」：它读取 `core` 的状态、
写入 `core` 的账本，但自己**不持有账本、不发行凭证、不折叠协议状态**。

判据是一条编译期事实：`periphery` 的合约 `import @core/`，`tools` 的合约不 import 任何协议合约。
新增合约归属哪个仓库按「是否依赖协议已部署合约」判定，见
[repositories.md](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/repositories.md)。

## 文档入口

| 目标 | 权威入口 |
| --- | --- |
| 面向社区的协议规则与术语 | [LOVE20 协议文档](https://github.com/LOVE20BSC/docs/blob/main/index.md) · [正式术语表](https://github.com/LOVE20BSC/docs/blob/main/GLOSSARY.md) |
| LOVE20Hub 当前实现与 ABI | [LOVE20Hub.sol](src/LOVE20Hub.sol) · [ILOVE20Hub.sol](src/interfaces/ILOVE20Hub.sol) |
| 跨仓职责与历史设计记录 | [仓库关系](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/repositories.md) · [Hub 历史 ADR](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/adr/2026-11-14-periphery-hub-dual-sided-and-generic-lp.md) |
| 合约工程与事件规范 | [合约开发规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/dev-standards.md) · [事件规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/event-standards.md) · [错误规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/error-standards.md) |
| 部署与测试 | [部署](#部署) · [测试](#测试) |

`lib/core/docs/` 中的 Core 文档随 `lib/core` 的 Git 固定版本提供，是固定提交的依赖快照。本仓集成以该固定版本源码与测试为准，上游现行规格和白皮书由 [`core/docs/`](https://github.com/LOVE20BSC/core/tree/main/docs) 维护。本仓升级 Core 时同步 `lib/core` 指针。

## 合约

| 合约 | 角色 |
| --- | --- |
| [LOVE20Hub](src/LOVE20Hub.sol) | 双边流动性质押、双边组 LP、报价 |

`LOVE20Hub` 把兑换、双边资产准备、流动性质押或组 LP 和剩余资产退款组合为一笔交易。有流动性的市场支持单币输入。ERC20 入口允许任一侧为零。原生币入口使用 `msg.value` 提供包装原生币一侧，要求 `msg.value > 0`，另一侧 ERC20 数量允许为零。

| 入口 | 资金形态及代币对 | 返回值 |
| --- | --- | --- |
| `stakeLiquidityWithToken` | 两种 ERC20，已登记社区代币及其父币 | `govPowerAdded`、`liquiditySharesAdded` |
| `stakeLiquidityWithNative` | 社区代币及原生币，父币必须是 `WRAPPED_NATIVE_ADDRESS` | `govPowerAdded`、`liquiditySharesAdded` |
| `addLiquidityWithToken` | 任意两个不同且非零地址的兼容 ERC20 | `liquidity` |
| `addLiquidityWithNative` | ERC20 及原生币，ERC20 须与 `WRAPPED_NATIVE_ADDRESS` 不同 | `liquidity` |

四个入口的参数均使用结构体。质押入口通过 `Launch` 校验社区代币登记，读取其父币，按 `memberId` 调用 Core 的 `Stake.stakeLiquidity`，由 Core 持有 LP 并记录流动性质押份额及治理权。组 LP 入口直接调用固定 DEX 的 Factory 和 Router，由 Router 为非零 `to` 地址铸出 LP。组 LP 的业务范围覆盖该 DEX 支持的代币对。

调用者支付 ERC20 时应事先授权 Hub。质押入口对 `memberId` 只检查身份存在，任意地址可为已有 MemberNFT 增加质押。四个写入口均使用 `nonReentrant`，依次校验输入、准备两侧资产、完成质押或组 LP、核对最低到账量并退款。完整参数顺序和错误签名见 [ILOVE20Hub.sol](src/interfaces/ILOVE20Hub.sol)。

### 报价

四个报价函数均为 `view`。

| 函数 | 参数 | 返回结构 |
| --- | --- | --- |
| `quoteLp` | `tokenA, tokenB, amountADesired, amountBDesired` | `LpQuote` |
| `quoteLpWithNative` | `tokenAddress, amountTokenDesired, amountNativeDesired` | `LpQuote` |
| `quoteStakeLiquidity` | `tokenAddress, tokenAmountDesired, parentTokenAmountDesired, memberId, promisedWaitingPhases` | `StakeLiquidityQuote` |
| `quoteStakeLiquidityWithNative` | `tokenAddress, tokenAmountDesired, parentTokenAmountDesired, memberId, promisedWaitingPhases` | `StakeLiquidityQuote` |

报价中的 `hasLiquidity` 表示 Pair 至少一侧储备非零。`willSwap`、`swapTokenIn`、`swapTokenOut`、`amountToSwap`、`amountOutFromSwap` 描述计划的兑换。兑换量为零时这组字段取默认值。`expectedLiquidity` 是预计铸出的 LP 数量。

| 含义 | `LpQuote` 字段 | `StakeLiquidityQuote` 字段 |
| --- | --- | --- |
| 兑换完成后两侧准备量 | `preparedAmountA`, `preparedAmountB` | `preparedTokenAmount`, `preparedParentTokenAmount` |
| 按预计的兑换后储备折算的入池量 | `usableAmountA`, `usableAmountB` | `usableTokenAmount`, `usableParentTokenAmount` |
| 预计铸出的 LP | `expectedLiquidity` | `expectedLiquidity` |
| 质押新增份额、成员追加后的份额及新增治理权 | — | `liquiditySharesAdded`, `liquidityShares`, `govPowerAdded` |

预计退款量为各侧 `prepared - usable`。原生币报价使用 `WRAPPED_NATIVE_ADDRESS` 作为代币对的一侧，并使用入参表示原生币数量。原生币写入时需满足有效 `msg.value` 的约束。

质押报价以调用时 `Stake.totalStake` 返回的社区总份额、可提取 LP 和 `Stake.memberStake` 返回的成员现有份额及等待期为基数。

```text
liquiditySharesAdded = expectedLiquidity                        (totalLiquidityShares == 0 或 withdrawableLp == 0)
liquiditySharesAdded = floor(totalLiquidityShares × expectedLiquidity / withdrawableLp)  (其他情况)
liquidityShares = memberLiquidityShares + liquiditySharesAdded
govPowerAdded = liquidityShares × promisedWaitingPhases
              - memberLiquidityShares × currentPromisedWaitingPhases
```

Hub 使用同一套兑换计划计算读写路径。报价通过 Router 的 `getAmountsOut` 读取计划兑换量的预计输出，据此估算入池量和 LP。所有报价是查询时点的预估值，实际操作同时取决于 DEX 储备及 Core 执行时的质押状态和手续费重分类。客户端可据报价选择最低到账量，交易结果以实际返回值和事件为准。[报价实现](src/LOVE20Hub.sol)

### 空池与缺池

- Pair 尚不存在时，组 LP 可在两侧均有正数输入的情况下首次注资，由 Hub 调用 Factory 的 `createPair` 后调用 Router。质押要求已有 Pair，缺失时回滚 `PairMissing(tokenAddress)`。Core 的 Launch 在社区代币发射时创建或复用对应 Pair。
- Pair 两侧储备均为零时，两条路径均要求双边输入，跳过兑换。首次铸出 LP 的报价为 `floor(sqrt(a × b)) - 1000`，具体初始流动性条件由兼容 DEX 检查。
- 组 LP 缺池时，或者已有 Pair 的双侧储备均为零时，仅一侧有正数输入会回滚 `PairWithoutLiquidity(tokenA, tokenB)`。

### 依赖注入与 DEX 费率

构造函数**只接受一个参数** `stakeAddress`。地址依赖与两个 DEX 费率全部由它派生：

```text
stakeAddress
├─ STAKE_ADDRESS         ← stakeAddress
├─ ROUTER_ADDRESS        ← Stake.ROUTER_ADDRESS()
├─ PAIR_FACTORY_ADDRESS  ← Stake.PAIR_FACTORY_ADDRESS()
├─ LAUNCH_ADDRESS        ← Stake.LAUNCH_ADDRESS()
├─ MEMBER_NFT_ADDRESS    ← Stake.MEMBER_NFT_ADDRESS()
├─ WRAPPED_NATIVE_ADDRESS ← Router.WETH()
├─ SWAP_FEE_FOR_LP_RATIO       ← Stake.SWAP_FEE_FOR_LP_RATIO()
└─ SWAP_FEE_FOR_PROTOCOL_RATIO ← Stake.SWAP_FEE_FOR_PROTOCOL_RATIO()
```

全部绑定在构造时固定为 `immutable`，通过对应 getter 公开。

Hub 从 Stake 读取两个 `1e18` 精度的 DEX 费率参数。下表为测试中的配置组合，实际部署以 Stake 的不可变 getter 为准。

| 参数 | 含义 | 本地 `dex` | Uniswap V2 | Pancake 主网 | Pancake 测试网 |
| --- | --- | --- | --- | --- | --- |
| `SWAP_FEE_FOR_LP_RATIO` | 留给 LP 的手续费 | `3000000000000000` | `2500000000000000` | `1700000000000000` | `1500000000000000` |
| `SWAP_FEE_FOR_PROTOCOL_RATIO` | 协议抽走的手续费 | `0` | `500000000000000` | `800000000000000` | `500000000000000` |
| 合计（= swap 费率） | | 0.30% | 0.30% | 0.25% | 0.20% |

兑换计算使用扣除手续费后的净额比例 `1e18 - (lp + proto)`，约分后参与兑换计划计算。构造函数校验 LP 费率为正、协议费率小于 LP 费率、两项之和小于 `1e18`，并验证约分后的兑换系数符合计算范围。错误依次为 `ZeroLpFeeRatio`、`ProtocolFeeRatioNotBelowLpRatio`、`SwapFeeRatiosConsumeTheWholeAmount` 与 `SwapFeeSumBreaksTheClosedForm`。

权威配置在 Core 部署的 `core.params`。`DeployHub.s.sol` 在广播前核对 Stake 与派生依赖的代码和地址、费率范围。当配置 `SWAP_FEE_PROBE_TOKEN` 时，部署脚本用 Router 的 `getAmountsOut` 交叉核验实际 DEX 费率。`21_check_hub.sh` 在部署后复核全部绑定与费率。

### 协议抽成公式

Hub 的报价使用以下公式预测 Pair 铸给协议的 LP 数量。

```text
feeLp = supply · (rootK − rootKLast) · k / (a·rootK + k·rootKLast)
```

其中 `k/a` 是协议费率与 LP 费率的约分比例。Uniswap V2 为 `1/5`，Pancake 主网配置为 `8/17`，Pancake 测试网配置为 `1/3`。报价使用计划兑换后的储备推算 `rootK`。当协议费率为零、Factory 的 `feeTo` 为零、`kLast` 为零或 `rootK <= rootKLast` 时，预计协议费铸造量为零。正常报价以 `supply + feeLp` 为有效 LP 供应量，按入池量计算用户的 `expectedLiquidity`。

### 滑点容忍度（最少到账）与截止时间

四个写入口在区块时间超过 `deadline` 时回滚 `DeadlineExpired(deadline)`，与 Core 使用同一错误签名；等于截止时间仍允许执行。

`Stake.stakeLiquidity` 按实际 Pair 储备折算两种代币的入池量，并返回本次新增治理权及流动性质押份额。Hub 采用调用者指定的最终新增份额或 LP 数量作为最低到账约束。

| 路径 | 最低到账参数 | 检查时机及错误 |
| --- | --- | --- |
| 两种质押入口 | `minLiquidityShares` | Core 调用完成后，若实际 `liquiditySharesAdded` 小于该值，回滚 `InsufficientLiquidityShares(shares, minShares)` |
| 两种组 LP 入口 | `minLiquidity` | Router 铸造 LP 后，若实际 `liquidity` 小于该值，回滚 `InsufficientLiquidity(liquidity, minLiquidity)` |

两个参数的单位分别为新增流动性质押份额和实际铸出的 LP，允许传零。兑换调用使用 `amountOutMin = 1`，组 LP 调用 Router 时两个资产数量的最小值参数均为零。客户端应根据报价和自己可接受的变化设置最终最低到账量及 `deadline`。未达到最低量、超时或底层调用失败时整笔交易回滚。

### 兑换输入范围

在有储备的路径，Hub 执行 `_swapPlan` 时校验两侧期望量均不超过 `uint112.max`，否则回滚 `AmountExceeded(amount, maxAmount)`。Pair 自行核对最终储备范围，实际入池量由 DEX 按储备折算。

### 等待期与报价

质押的四个读写入口完成基本金额检查后，通过 `MemberNFT.ownerOf(memberId)` 校验身份存在，再检查 `promisedWaitingPhases` 是否位于 Stake 的 `PROMISED_WAITING_PHASES_MIN()` 至 `PROMISED_WAITING_PHASES_MAX()` 的闭区间。超出范围回滚 `InvalidPromisedWaitingPhases(value, minPhases, maxPhases)`。

已有流动性质押份额的成员通过 Hub 追加质押时，须沿用 `Stake.memberStake(tokenAddress, memberId)` 返回的等待期。Hub 在完成资产准备、调用 Stake 之前自行读取成员仓位，申请值与当前值不同时回滚 `PromisedWaitingPhasesMismatch(requested, current)`。首次建立仓位可在允许范围内选择等待期。

质押报价在计算预计入池量后读取成员仓位。报价拒绝小于当前等待期的请求，回滚 `PromisedWaitingPhasesMismatch`，允许输入较大的等待期以估算提高承诺等待期再追加质押时的合计新增治理权。对于已有仓位，NFT 持有人可先直接调用 `Stake.increasePromisedWaitingPhases` 提高等待期，再按更新后的等待期通过 Hub 追加质押。Core 的解锁状态等质押条件在实际调用 Stake 时检查。[Core Stake 规格](https://github.com/LOVE20BSC/core/blob/main/docs/specs/04-stake.md#increasepromisedwaitingphases)

### 退款

Hub 按本次交易相对于操作前余额的变化记录 `prepared` 与 `remaining`，并将未入池的两侧资产退款给 `msg.sender`。通用组 LP 的 `to` 仅指定 LP 的接收者。

- ERC20 入口按各侧代币退款，包括以 ERC20 形式输入的 WrappedNative。
- 原生币入口把包装原生币一侧的剩余金额通过 `withdraw` 解包并转回调用者，另一侧以 ERC20 退款。原生币转账失败回滚 `NativeRefundFailed()`，直接向 Hub 的 `receive` 转入原生币仅允许 WrappedNative 合约调用，否则回滚 `NativeTokenSenderRejected(sender)`。
- 通用组 LP 的普通 ERC20 输入、Pair 接收量、兑换输入与输出，以及普通 ERC20 退款均校验实际到达数量。接收量与预期不等时回滚 `InexactTokenTransfer(tokenAddress, expected, received)`。已注册的社区代币与包装原生币的直接收付按其固定转账实现处理。Router 与 Stake 的临时代币授权在相应操作完成后清零。

原生币事件中的金额以对应包装原生币的最小单位表示。[资产与退款实现](src/LOVE20Hub.sol)

## 事件

事件按质押与组 LP 两类事实配置根键。事件声明和分组分别见 [ILOVE20Hub.sol](src/interfaces/ILOVE20Hub.sol) 及 [event-families.txt](script/events/event-families.txt)。

| 族 | 根键 | 事件 | 三个 indexed 槽 |
| --- | --- | --- | --- |
| `periphery.hub` | 社区代币 | `HubLiquidityStakedWithToken` / `HubLiquidityStakedWithNative` | `tokenAddress` / `memberId` / `caller` |
| `periphery.pair` | Pair | `HubLiquidityAddedWithToken` / `HubLiquidityAddedWithNative` | `pairAddress` / `to` / `caller` |

质押事件依次记录 `preparedTokenAmount`、`preparedParentTokenAmount`、`remainingTokenAmount`、`remainingParentTokenAmount`。成员份额、治理权、等待期及成员持有人等质押业务数据由同一交易中 Core 的 `LiquidityStaked` 事件记录。

组 LP 事件依次记录 `preparedAmountA`、`preparedAmountB`、`remainingAmountA`、`remainingAmountB`、`liquidity`。最后一项为 Router 返回的实际铸出 LP 数量。原生币路径的 B 侧对应 WrappedNative。Hub 在首次建池前通过 Factory 查询或创建 Pair，事件使用 Factory 返回的实际 Pair 地址。

四个 Hub 事件均在退款完成后发出。`prepared` 减 `remaining` 为对应一侧实际入池量，可与 Core 或 Router 的实际操作对账。索引器使用各事件的发射合约地址和 `topic0` 解析事实。槽位与字段顺序见 [事件规范 §6.1](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/event-standards.md#61-字段顺序)。

## 门禁

```bash
forge build --locked
forge build --force --deny warnings
forge build --sizes
forge test --summary
forge lint
python3 script/events/check-events.py
python3 test/deploy_scripts_test.py
```

运行时代码须满足单合约 24,576 字节上限。CI 配置见 [.github/workflows/ci.yml](.github/workflows/ci.yml)。
`test/deploy_scripts_test.py` 守的是 shell 脚本的回归（`forge test` 看不到的那一层）。

## 依赖

### 工具链前置

| 工具 | 用途 |
| --- | --- |
| Foundry `1.8.1`+（`forge`） | 编译、测试、lint、脚本 |
| `python3` | `script/events/check-events.py`、`test/deploy_scripts_test.py`；部署脚本 `21_check_hub.sh` 也用它读 ABI |

| 依赖 | 用途 |
| --- | --- |
| `lib/core` | `IStake` / `ILaunch` / `IMemberNFT` / `ILOVE20Token`；`libs` 与 OpenZeppelin 经它传递 |
| `lib/forge-std` | 测试与脚本工具链 |

`remappings.txt` 列出实际 import 所需的三个别名：`@core/`、`@openzeppelin/contracts/`、`@forge-std/`。
`foundry.toml` 设 `auto_detect_remappings = false`，别名只追加不重指。

`lib/core` 与 `lib/forge-std` 均为 Git 子模块。版本由 gitlink 与
`foundry.lock` 在同一提交固定，`.gitmodules` 声明路径与 URL。首次检出时运行
`git submodule update --init --recursive`，随后可用 `forge build --locked` 验证锁定依赖。
升级 Core 时同步其嵌套子模块，并重跑本仓构建与测试。

## 部署

本仓的**已部署合约集合未冻结**（每个新外围合约都是一个新模块），因此按
[dev-standards.md §6.1](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/dev-standards.md#61-deploy-脚本)
**只按模块给入口，不设全仓统一的 `one_click_deploy.sh`**：统一入口要么重复部署已在链上的合约，
要么覆盖不了下一个新模块。

```bash
script/deploy/one_click_deploy_hub.sh <network>   # 入口：编排 11 → 21 → 31
script/deploy/11_deploy_hub.sh <network>          # 部署，写 addresses.hub.params
script/deploy/21_check_hub.sh <network>           # 只读复核，可重复运行
script/deploy/31_verify_hub.sh <network>          # 开源验证（按 VERIFY_SKIP_CHAIN_IDS 跳过）
```

新增模块 = 一套自包含脚本（`one_click_deploy_<x>.sh` + 自己的步骤脚本 + 自己的参数文件 + 自己的
`addresses.<x>.params`），编号在仓内按模块分段（`11`/`21`/`31`、`12`/`22`/`32`）。各模块的部署输入
互不要求存在。

### 网络配置

`script/network/<链名><链id>_<部署类型>/` 下：

| 文件 | 内容 |
| --- | --- |
| `.account` | keystore 账户、密码、验证 API Key 与私有 RPC（**不入库**，[配置模板](script/network/anvil31337_dev/.account.example)） |
| `network.params` | `CHAIN_ID`、公开 `RPC_URL` |
| `hub.params` | 只有一个可选项 `SWAP_FEE_PROBE_TOKEN`：一个与 WrappedNative 组成**已注资** pair 的代币，部署脚本广播前用它做一次 `getAmountsOut` 反解费率、与 `Stake` 报告的档案交叉校验；留空则跳过（本地链常没有已注资的池子）。**两个费率 key 不在这里**——它们住在 `core.params`，由 `Stake` 拥有 |
| `addresses.core.params` | 依赖方 `core` 的地址簿（从 `core` 复制） |
| `addresses.uniswapv2.params` | 依赖方 DEX 的 Router / Factory / WrappedNative（从 `dex` 复制） |
| `addresses.hub.params` | 本模块部署产物（`HUB_ADDRESS`） |

`script/network/verifier.params` 由所有网络共用：`ETHERSCAN_VERIFIER_URL` 与
`VERIFY_SKIP_CHAIN_IDS`。验证默认开启，只有列在跳过名单里的链才跳过——漏配的后果是该步骤失败，
而不是一条没验证的部署看起来像成功。`56` / `97` 不得出现在跳过名单。

## 测试

本仓 Foundry 测试使用带恒定乘积数学、首铸 LP 锁定及可配置协议费公式的 DEX mock。`MockStake` 按固定 Core 的储备比例规则转入折算后的两侧资产，维护测试所需的份额和等待期账本。完整 Core 质押与手续费重分类以固定 Core 版本的实现和测试为准。

| 测试 | 主要覆盖 |
| --- | --- |
| [StakeLiquidityTest](test/StakeLiquidityTest.t.sol) | ERC20、原生币及双边质押，最低新增份额，报价与实际份额、治理权增量对账，已有仓位的等待期约束，先提高等待期再追加质押 |
| [AddLiquidityTest](test/AddLiquidityTest.t.sol) | 组 LP 接收者、冷启动及新建 Pair、最低 LP 数量、只读报价、常规 DEX 与 Pancake 主网及测试网费率配置下的模拟报价对账 |
| [RefundAndRejectionTest](test/RefundAndRejectionTest.t.sol) | ERC20 和原生币退款、资产实际接收量、超时、缺少身份、代币登记与父币约束 |
| [HubEventsTest](test/HubEventsTest.t.sol) | 固定依赖、费率配置、事件根键与 indexed 槽、准备量、剩余量及两种事件类别 |
| [HubFailureTest](test/HubFailureTest.t.sol) | 参数错误、单币冷启动限制、原生币退款失败、兑换数量边界、费用交叉核验 |
| [deploy_scripts_test.py](test/deploy_scripts_test.py) | 部署脚本、参数来源、部署地址记录与开源验证配置 |

公开参数和地址会随仓库发布到 GitHub Pages。`network.params` 的 `RPC_URL` 只填公开节点；验证 API Key、密码和带凭据的私有 RPC 统一写入已忽略的 `.account`，其中 `RPC_URL` 可覆盖公开节点。部署步骤必需 `.account`；只读校验在它存在时读取；验证步骤仅在实际提交验证时要求其中的 `ETHERSCAN_API_KEY`，不接受环境变量补位。
