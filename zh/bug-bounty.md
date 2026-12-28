# Conflux Bug Bounty 计划

作为前沿的公链项目，Conflux深知系统安全性对于整个生态的重要性。为了保护Conflux系统基础设施，全面提升 系统安全性，Conflux开启开启了Bug Bounty计划，诚邀广大社区成员携手共同发掘并修补系统可能存在的⻛险 点。此计划不仅是维护平台安全与完整性的核心措施，积极倡导安全研究人员和白帽子以更加负责任的方式向官方 披露系统漏洞。欢迎来自安全研究人员和公众(简称“报告者”或“您”)帮助提高系统的安全性。如果您认为您在 Conflux的任何产品中发现了漏洞、隐私问题、暴露的数据或其他安全问题，我们希望根据此政策，通过 Bug Bounty 计划听取您的意⻅。

## Bug Scope

该计划测试范围主要覆盖 Conflux 官方开发的项目和产品，包括但不限于:

1. 多语言SDK框架:JavaScript, Python, Java, Go
2. 官方钱包和 DApp:Fluent Wallet, ConfluxHub
3. 基础设施服务:ConfluxScan, Confura Service

### 不在本次Bug Bounty计划覆盖的范围内的测试项目

为避免产生疑问，以下被认为超出当前政策范围且不符合 Bug Bounty 计划的示例:

- 社交工程学攻击(如钓⻥)
- 对第三方服务的漏洞攻击
- 拒绝服务攻击(DoS，DDoS)
- 拼写和文档中的小问题
- 产品体验反馈

尽管如此，我们仍可能奖励任何对系统整个安全状态有重大影响的错误，因此我们仍然鼓励您通过 Bug Bounty 或 其他方式报告相关错误。

## 赏金等级

我们根据漏洞的严重程度和影响范围，将赏金分为五个等级：

### 1. 信息（Informational）

描述：这些问题对系统安全没有直接影响，但报告有助于改进系统的整体安全性和健壮性。

奖励：无

> 随着 AI 辅助代码审查的普及，发现信息级问题的成本已大大降低，此类报告的数量也明显增加。因此，2026 年 12 月 22 日及之后提交的信息级问题不再发放奖励。我们仍欢迎您报告此类问题，并会据此改进系统。在此日期之前提交、尚未发放奖励的信息级报告，仍可获得 1 - 50 USD 奖励，具体金额取决于报告的价值（描述是否清楚、结论是否准确、是否给出修复建议等）。
>
> 严重等级由我们根据实际影响评估确定，不以报告中自行标注的等级为准。

例子：

安全建议
不涉及安全风险的代码改进建议

### 2. 低（Low）

描述：这些漏洞对系统安全性影响较小，但仍需修复以防未来可能被利用，例如信息泄露、次要配置错误等。

奖励：10 - 200 USD（此前已提交、尚未发放奖励的报告同样适用此区间）

例子：

非敏感信息泄露
次要配置错误

### 3. 中等（Medium）

描述：这些漏洞对系统安全有一定影响，但不会导致直接的灾难性后果，例如跨站脚本（XSS）、中等严重的智能合约漏洞等。

奖励：200 - 1000 USD

例子：

中等严重的智能合约漏洞
跨站脚本攻击

### 4. 高（High）

描述：这些漏洞可能导致系统部分功能失效或存在被利用的风险，例如权限提升、敏感数据泄露等。

奖励：1000 - 4000 USD

例子：

访问控制错误
导致用户数据被泄露的漏洞

### 5. 严重（Critical）

描述：这些漏洞对系统的安全性和完整性构成了严重威胁，例如未经授权的资金转移、严重的智能合约漏洞等。

奖励：4000 - 20000 USD

例子：

智能合约中的重大逻辑错误
能导致大规模资金损失的漏洞

## 参与指南

合规性: 请确保您的研究和提交遵循法律规定和道德标准。禁止针对进行任何破坏性测试或攻击。
尽责提交: 在发现漏洞后，请第一时间通过 GitHub 私密漏洞报告（Privately reporting a security vulnerability）向我们报告漏洞信息; 包含漏洞描述、漏洞PoC及修复建议。

### 一次只提交一个问题

建议每次只提交一个问题。如果发现了多个问题, 请分别提交报告, 每份都包含各自的漏洞描述、漏洞 PoC 及修复建议。

把多个问题合并在一份报告里会拖慢处理: 我们需要先拆分, 再转给各自的维护者, 并等全部评估完才能回复。根因相同的问题可以放在同一份报告中。

### 报告质量要求

以下规则适用于本节发布之后提交的报告。

- 每份报告都必须包含您亲自运行过的 PoC、受影响的版本或 commit, 以及实际影响。缺少任何一项, 我们可能直接关闭报告。
- 低（Low）级问题只有在报告证明了可复现的实际影响时才发放奖励。仅在理论上成立的问题按信息级处理。
- 多人报告同一问题时, 只有首个有效报告可获得奖励。根因相同的问题按一个问题计算。
- 可以使用 AI 工具, 但提交前必须亲自验证结果。
- 内容编造或 PoC 无法运行的报告会被关闭。多次提交此类报告的人可能会被封禁, 并失去获得奖励的资格。

### Bug PoC

Bug PoC 详情, 请参看[漏洞PoC指南及规则](./bug-poc.md)

### 参与方式

> **变更预告：** 新的提交平台 [bounty.conflux123.xyz](https://bounty.conflux123.xyz/) 将于 2027 年 1 月 1 日正式启用, 在此之前请继续通过 GitHub 提交。自该日起, 所有新报告都必须通过新平台提交。2027 年 1 月 1 日之前提交的报告仍会继续处理; 自该日起再通过旧渠道（GitHub 或邮件）提交的报告, 一律不再处理。

目前仅通过 GitHub 私密漏洞报告（[Privately reporting a security vulnerability](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately)）提交漏洞报告。为了让报告直达对应代码的维护者, 请提交到相应项目自己的仓库:

| 项目 | 提交到 |
|---|---|
| Conflux-Rust（节点） | [conflux-rust](https://github.com/Conflux-Chain/conflux-rust/security/advisories/new)（有效性标准见[说明](../conflux-rust-note.md)） |
| SDK（JavaScript / Python / Java / Go） | [js-conflux-sdk](https://github.com/Conflux-Chain/js-conflux-sdk/security/advisories/new) |
| ConfluxScan、Confura Service | [confura](https://github.com/Conflux-Chain/confura/security/advisories/new) |
| Fluent Wallet | [helios](https://github.com/Conflux-Chain/helios/security/advisories/new) |
| ConfluxHub 及其他范围内项目 | [bug-bounty-program](https://github.com/Conflux-Chain/bug-bounty-program/security/advisories/new)（本仓库） |

提交流程:

1. 点击上表中对应项目的 **Report a vulnerability** 链接（也可从对应仓库的 **Security** 标签页进入）
2. 在报告表单中填写漏洞描述、严重程度、漏洞 PoC 及修复建议
3. 提交后, GitHub 会创建一个私密的 Security Advisory, 仅您和 Conflux 维护者可见, 后续沟通将在该私密报告中进行

如果不确定应该提交到哪里, 直接报告到 [bug-bounty-program](https://github.com/Conflux-Chain/bug-bounty-program/security/advisories/new), 我们会在内部转给对应的维护者。

在[漏洞公开](#漏洞公开)一节约定的日期之前, 请勿通过公开 Issue 或其他公开渠道披露漏洞。

### 响应时间

我们力争在 3 个工作日内确认收到报告, 并在 14 天内给出初步定级。如需跟进, 请在原报告中留言。

### 联系我们

如对本计划有疑问, 请发送邮件至 build@confluxnetwork.org。漏洞报告请通过 GitHub 提交, 不要发送邮件。

## 奖励发放

评估：我们将根据漏洞模块的重要性, 实际影响和发现难度进行评估, 并确定奖励等级。
发放：奖励将在漏洞确认并修复后，通过加密货币或其他合适的方式发放。

## 漏洞公开

- 修复版本发布后, 我们会通过 GitHub Security Advisory 公开漏洞细节和修复方案, 并在适当时申请 CVE。
- 不涉及资金安全的问题, 我们可能会在修复版本发布前公开。报告者仍需等我们公开后再对外披露。
- 节点漏洞无论是否涉及资金安全, 都会等主要节点完成升级后再公开细节。
- 对于已确认的漏洞, 我们力争在收到报告后 90 天内公开。如果修复或升级需要更长时间, 我们会与报告者商定新的日期。
- 我们会在公告中为报告者署名, 报告者希望匿名的除外。

## Bug Bounties 的重要性

鉴于Conflux在去中心化应用、金融服务和智能合约领域的领先地位，确保其网络安全显得尤为重要。Bug Bounty 计划的实施不仅增强了Conflux协议的安全性，有效预防了潜在的恶意利用，而且激发了社区成员对平台持续开发 和维护的热情参与。通过这一计划，希望在白帽子、安全研究人员和社区用户的共同努力下协助Conflux构建一个 更加安全、可靠的区块链生态系统，为用户和企业提供强有力的支持。
