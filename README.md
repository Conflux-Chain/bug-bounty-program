# Conflux Bug Bounty Program

As a cutting-edge public chain project, Conflux deeply understands the importance of system security for the entire ecosystem. To protect the Conflux system infrastructure and comprehensively enhance system security, Conflux has launched the Bug Bounty program. We sincerely invite our community members to join hands in discovering and fixing potential risks in the system. This program is not only a core measure to maintain the platform's security and integrity but also actively encourages security researchers and white hats to disclose system vulnerabilities to the official in a more responsible manner. We welcome security researchers and the public (referred to as "reporters" or "you") to help improve the system's security. If you believe you have found vulnerabilities, privacy issues, exposed data, or other security problems in any Conflux products, we hope to hear your suggestions through the Bug Bounty program according to this policy.

## Bug Scope

The scope of this program primarily covers Conflux's officially developed projects and products, including but not limited to:

1. Multi-language SDK frameworks: JavaScript, Python, Java, Go
2. Official wallets and DApps: Fluent Wallet, ConfluxHub
3. Infrastructure services: ConfluxScan, Confura Service

Note about [Conflux-Rust](./conflux-rust-note.md)

### Items not covered by this Bug Bounty program

To avoid any confusion, the following are considered outside the current policy scope and do not qualify for the Bug Bounty program:

- Social engineering attacks (e.g., phishing)
- Vulnerability attacks on third-party services
- Denial of Service attacks (DoS, DDoS)
- Minor issues in spelling and documentation
- Product experience feedback

Nevertheless, we may still reward any errors that have a significant impact on the overall security of the system, so we still encourage you to report relevant errors through the Bug Bounty or other means.

## Known Issue Assurance

Conflux commits to providing Known Issue Assurance to bug submissions through their program. This means that Conflux will either disclose known issues publicly or at the very least privately via a self-reported bug submission in order to allow for a more objective and streamlined mediation process to prove that an issue is known. Otherwise, assuming the bug report itself is valid, it would result in the bug report being considered in-scope and due 100% of the reward with respect to the bug bounty program terms.

## Bounty Levels

We categorize the bounties into five levels based on the severity and impact range of the vulnerabilities:

### 1. Informational

Description: These issues do not directly impact system security but help improve the overall security and robustness of the system.

Reward: None

> With AI-assisted code review, the cost of finding informational issues has dropped sharply, and we now receive many reports of this kind. Informational findings submitted on or after December 22, 2026 are therefore not eligible for a reward. You are still welcome to report them, and we will use them to improve the system. Informational reports submitted before that date and not yet paid remain eligible for 1 - 50 USD, depending on how useful the report is (clarity, accuracy, and whether a fix is suggested).
>
> The severity level is determined by our evaluation of the actual impact, not by the severity stated in the report.

Examples:

- Security suggestions
- Code improvement suggestions that do not involve security risks

### 2. Low

Description: These vulnerabilities have a minor impact on system security but still need to be fixed to prevent possible future exploitation, such as information leakage, minor configuration errors, etc.

Reward: 10 - 200 USD (this range also applies to earlier reports whose reward has not yet been paid)

Examples:

- Non-sensitive information leakage
- Minor configuration errors

### 3. Medium

Description: These vulnerabilities have a certain impact on system security but will not result in direct catastrophic consequences, such as cross-site scripting (XSS), moderately severe smart contract vulnerabilities, etc.

Reward: 200 - 1000 USD

Examples:

- Moderately severe smart contract vulnerabilities
- Cross-site scripting attacks

### 4. High

Description: These vulnerabilities may cause partial system functionality failure or carry exploitation risks, such as privilege escalation, sensitive data leakage, etc.

Reward: 1000 - 4000 USD

Examples:

- Access control errors
- Vulnerabilities leading to user data leakage

### 5. Critical

Description: These vulnerabilities pose a serious threat to the security and integrity of the system, such as unauthorized fund transfers, severe smart contract vulnerabilities, etc.

Reward: 4000 - 20000 USD

Examples:

- Major logical errors in smart contracts
- Vulnerabilities that could lead to large-scale fund losses

> Payouts are handled by the Conflux Network team directly and are denominated in USD. However, payments are done in CFX on Conflux.
> The calculation of the net amount rewarded is based on the average price between CoinMarketCap.com and CoinGecko.com at the time the bug report was submitted.
> No adjustments are made based on liquidity availability.


## Participation Guidelines

- Compliance: Please ensure your research and submissions comply with legal regulations and ethical standards. It is prohibited to conduct any destructive testing or attacks.

### Responsible Submission

After discovering a vulnerability, please report the vulnerability information to us as soon as possible via GitHub's private vulnerability reporting (see [Participation Methods](#participation-methods)); include a vulnerability description, vulnerability PoC, and repair suggestions.

### One Issue per Report

Please report one issue at a time. If you have found several issues, send a separate report for each one, with its own description, PoC, and repair suggestion.

A report that combines several issues takes longer to handle: we have to split it up, pass each part to the right maintainers, and finish evaluating all of them before we can reply. Issues that share the same root cause can stay in one report.

### Report Quality

These rules apply to reports submitted after this section was published.

- Every report must include a PoC that you have run yourself, the affected version or commit, and the actual impact. We may close reports that lack any of these.
- Low severity findings are rewarded only if the report demonstrates a reproducible, real impact. Theoretical issues are treated as informational.
- If several people report the same issue, only the first valid report is eligible for a reward. Findings with the same root cause count as one issue.
- You may use AI tools, but you must verify the result yourself before submitting.
- We close reports with fabricated content or a PoC that does not work. Reporters who repeatedly submit such reports may be blocked and lose eligibility for rewards.

### Bug PoC

For Bug PoC details, please refer to [Vulnerability PoC Guide and Rules](./bug-poc.md)

### Restrictions on Security Researcher Eligibility

Security researchers who fall under any of the following are ineligible for a reward

- Current employees, vendors (auditors), partners and contractors are not eligible to participate in the bug bounty program

### Participation Methods

> **Upcoming change:** Our new submission platform, [bounty.conflux123.xyz](https://bounty.conflux123.xyz/), officially takes effect on January 1, 2027. Until then, please keep reporting through GitHub. From that date, all new reports must be submitted on the new platform. Reports submitted before January 1, 2027 will still be processed; reports submitted through the old channels (GitHub or email) on or after that date will not.

Vulnerabilities are reported only through GitHub's private vulnerability reporting ([Privately reporting a security vulnerability](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately)). To keep reports with the maintainers of the affected code, please submit to the repository of the corresponding project:

| Project | Report to |
|---|---|
| Conflux-Rust (node) | [conflux-rust](https://github.com/Conflux-Chain/conflux-rust/security/advisories/new) (see [note](./conflux-rust-note.md) for validity criteria) |
| SDKs (JavaScript / Python / Java / Go) | [js-conflux-sdk](https://github.com/Conflux-Chain/js-conflux-sdk/security/advisories/new) |
| ConfluxScan, Confura Service | [confura](https://github.com/Conflux-Chain/confura/security/advisories/new) |
| Fluent Wallet | [helios](https://github.com/Conflux-Chain/helios/security/advisories/new) |
| ConfluxHub and any other project in scope | [bug-bounty-program](https://github.com/Conflux-Chain/bug-bounty-program/security/advisories/new) (this repository) |

How to submit:

1. Follow the **Report a vulnerability** link for the corresponding project above (also reachable from that repository's **Security** tab)
2. Fill in the report form with the vulnerability description, severity, PoC, and repair suggestions
3. Once submitted, GitHub creates a private security advisory visible only to you and the Conflux maintainers; all further discussion takes place privately there

If you are not sure where to file a report, just submit it to [bug-bounty-program](https://github.com/Conflux-Chain/bug-bounty-program/security/advisories/new); we will route it to the right maintainers internally.

Please do not open a public issue or disclose the vulnerability through any other public channel before the date agreed under [Disclosure](#disclosure).

### Response Time

We aim to confirm receipt within 3 business days and to give an initial severity assessment within 14 days. Please keep follow-up questions in the original report.

### Contact Us

If you have questions about the program, email build@confluxnetwork.org. Please submit vulnerability reports through GitHub, not by email.

## Bounty Issuance

- Evaluation: We will evaluate based on the importance of the vulnerability module, actual impact, and discovery difficulty, and determine the bounty level.
- Issuance: Rewards will be issued after the vulnerability is confirmed and fixed, through cryptocurrency or other appropriate means.

## Disclosure

- After a fix is released, we publish the vulnerability details and the fix in a GitHub Security Advisory, and request a CVE where appropriate.
- We may publish issues that do not affect the security of funds before a fix is released. Reporters should still wait for us to publish first.
- For node vulnerabilities, we publish the details only after the major nodes have upgraded, whether or not funds are affected.
- We aim to disclose confirmed vulnerabilities within 90 days of the report. If a fix or upgrade needs longer, we will agree on a new date with the reporter.
- We credit the reporter in the advisory unless they prefer to stay anonymous.

## Importance of Bug Bounties

Given Conflux's leading position in decentralized applications, financial services, and smart contracts, ensuring its network security is particularly important. The implementation of the Bug Bounty program not only enhances the security of the Conflux protocol and effectively prevents potential malicious exploitation but also stimulates the enthusiastic participation of community members in
