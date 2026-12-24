<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Freesialuo">
</picture>

[English](README.md) · **简体中文**

我是 Freesialuo，北美高校的大三学生。我做的是出了问题也必须继续工作的软件：用 Rust 和 Go 写自托管服务和命令行工具，用 C# 写游戏里的飞行辅助模组。

**可接受带薪工作**（实习、兼职或合同）· 具备合法的本地工作身份 · [freesiaxstar@gmail.com](mailto:freesiaxstar@gmail.com)

<!-- numbers:start -->
过去 12 个月：**2,195** 次贡献 · **964** 次提交 · **254** 个 PR · 更新于 2026-12-21
<!-- numbers:end -->

#### 项目

- **[CalRelay](https://github.com/freesialuo/CalRelay)**（Rust）：自托管的日历中枢，从持久化队列发送提醒。有 400 多个 Rust 测试、Kani 证明，以及在投递过程中强杀服务进程的系统测试。
- **[contrib-scout](https://github.com/freesialuo/contrib-scout)**（Rust）：AI 编程代理在寻找开源 Issue 时共用的“笔记本”。已发布到 npm，有 7 项必过检查，其中包括在 5 个平台上的原生测试。
- **[dwave](https://github.com/freesialuo/dwave)**（Rust）：只读工具，用来查找和跟踪 Drips Wave 各计划里的 Issue。有 450 多个离线运行的测试，同步不超出请求预算。
- **[Kairos](https://github.com/freesialuo/kairos)**（Rust、WebAssembly）：运行在 Cloudflare Workers 上的日历应用，通行密钥校验为自行实现。
- **[Mayday Landing Assist](https://github.com/freesialuo/mayday-landing-assist)**（C#、Python）：Mayday Airways 的着陆辅助模组。一条可解释的制导律加一个有界的学习修正量，在 JAX 写的飞行物理孪生里训练。
- **[DCPortal](https://github.com/freesialuo/dcPortal)**（Go）：面向私有 Discord Bot 的授权安装门户。

#### 已合并到上游

- **[mcp-grafana](https://github.com/grafana/mcp-grafana)**（Grafana，Go）：[#1890](https://github.com/grafana/mcp-grafana/pull/1890)
- **[MaaEnd](https://github.com/MaaEnd/MaaEnd)**（游戏自动化）：[#7558](https://github.com/MaaEnd/MaaEnd/pull/7558)、[#7881](https://github.com/MaaEnd/MaaEnd/pull/7881)、[#7939](https://github.com/MaaEnd/MaaEnd/pull/7939)、[#8056](https://github.com/MaaEnd/MaaEnd/pull/8056)
- **[rocketmq-rust](https://github.com/mxsm/rocketmq-rust)**（Rust）：[#12981](https://github.com/mxsm/rocketmq-rust/pull/12981)

<details>
<summary><b>Stellar Wave 的项目：</b>16 个仓库里的 27 个 PR</summary>

Bimex [#489](https://github.com/David1984TK/Bimex/pull/489)、[#490](https://github.com/David1984TK/Bimex/pull/490)、[#491](https://github.com/David1984TK/Bimex/pull/491)、[#495](https://github.com/David1984TK/Bimex/pull/495) · cougr [#583](https://github.com/salazarsebas/cougr/pull/583)、[#584](https://github.com/salazarsebas/cougr/pull/584)、[#588](https://github.com/salazarsebas/cougr/pull/588)、[#599](https://github.com/salazarsebas/cougr/pull/599) · Hamplard [#1064](https://github.com/Hamplard-Hub/Hamplard--contracts/pull/1064)、[#1086](https://github.com/Hamplard-Hub/Hamplard--contracts/pull/1086) · kindfi [#1181](https://github.com/kindfi-org/kindfi/pull/1181)、[#1182](https://github.com/kindfi-org/kindfi/pull/1182) · mimir-markets [#1298](https://github.com/mimir-stellar/mimir-markets/pull/1298)、[#1312](https://github.com/mimir-stellar/mimir-markets/pull/1312) · soroban-quest [#464](https://github.com/JafetCHVDev/soroban-quest/pull/464)、[#465](https://github.com/JafetCHVDev/soroban-quest/pull/465) · Wraith docs [#261](https://github.com/wraith-protocol/docs/pull/261)、[#262](https://github.com/wraith-protocol/docs/pull/262) · akkuea [#1520](https://github.com/akkuea/akkuea/pull/1520) · mercato-dapp [#348](https://github.com/mercato-supply-chain/mercato-dapp/pull/348) · Mimir telegram-bot [#1458](https://github.com/mimir-stellar/telegram-bot/pull/1458) · Quoin [#345](https://github.com/SkyyNineCrew/Quoin/pull/345) · soroban-security-portal [#316](https://github.com/Inferara/soroban-security-portal/pull/316) · soroban-upgrade-manager [#312](https://github.com/ogenyialice120/soroban-upgrade-manager/pull/312) · stellar-app-os [#2163](https://github.com/Farm-credit/stellar-app-os/pull/2163) · TaskChain [#294](https://github.com/Lumina-eX/TaskChain/pull/294) · Wraith SDK [#310](https://github.com/wraith-protocol/sdk/pull/310)

</details>

<details>
<summary><b>我怎么做事（附证据）</b></summary>

- **为故障而设计。** CalRelay 的系统测试会[强杀服务](https://github.com/freesialuo/CalRelay/pull/203)、[让订阅停滞](https://github.com/freesialuo/CalRelay/pull/207)、[锁住数据库](https://github.com/freesialuo/CalRelay/pull/217)，然后检查已投递的提醒不会重发、[被中断的提醒最终送达](https://github.com/freesialuo/CalRelay/pull/211)。
- **证明测试覆盖不到的地方。** 用 [Kani 做有界模型检查](https://github.com/freesialuo/CalRelay/blob/main/docs/formal-verification.md)，并通过改动代码确认每个证明能够检出错误。
- **先建模，再控制。** Landing Assist 把控制权限放在学习模型之外（[设计说明](https://github.com/freesialuo/mayday-landing-assist/blob/main/README.zh-CN.md#设计要点)）。
- **把安全做进设计里。** [不依赖第三方认证服务的通行密钥](https://github.com/freesialuo/kairos/blob/main/docs/2026-11-18-rust-architecture.md)、[加密存储并支持密钥轮换的凭据](https://github.com/freesialuo/CalRelay/blob/main/docs/credential-security.md)、[有防护的对外请求](https://github.com/freesialuo/CalRelay/blob/main/docs/remote-fetch.md)。
- **交付。** npm 版本会[对即将发布的那份归档本身做冒烟测试](https://github.com/freesialuo/contrib-scout/blob/main/.github/workflows/release.yml)，并通过 [npm 可信发布](https://github.com/freesialuo/dwave/blob/main/.github/workflows/release.yml)上线。
- **管理流程。** 在 CalRelay 里：Issue、分支、PR、必需的 CI 门禁、我本人的批准。AI 编程代理遵守[同一套规则](https://github.com/freesialuo/CalRelay/blob/main/AGENTS.md)。

</details>

**接下来：** 完成 CalRelay 首个版本的验收 · 校准 Landing Assist 的飞行孪生 · 推动我在 MaaEnd 和 Stellar 项目里的待审 PR 通过评审。
