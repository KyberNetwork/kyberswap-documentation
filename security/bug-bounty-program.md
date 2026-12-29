# Bug Bounty Program

The KyberSwap Bug Bounty Program rewards security researchers who find and responsibly report vulnerabilities in KyberSwap's smart contracts, website and production systems.

{% hint style="info" %}
To report a vulnerability, email [security@kyber.network](mailto:security@kyber.network). See [How to submit a report](bug-bounty-program.md#how-to-submit-a-report).
{% endhint %}

## Overview

Rewards scale with severity and impact. Each valid report is rated on a four-level scale: Critical, High, Medium or Low.

Audit reports for KyberSwap contracts are listed on <a href="audits.md" target="_blank">Audits</a>.

## Scope

The program covers four areas.

### Smart contracts

<table data-search="false"><thead><tr><th>Product</th><th>Contract addresses</th><th>Eligible contracts</th></tr></thead><tbody><tr><td>KyberSwap Aggregator</td><td><a href="../developer-guide/aggregator-api/contracts.md">Contracts &#x26; Addresses</a></td><td>KSAggregationRouterV3, MetaAggregationRouterV2</td></tr><tr><td>Zap as a Service (ZaaS)</td><td><a href="../developer-guide/zap-as-a-service-zaas-api/contracts-and-addresses.md">Contracts &#x26; Addresses</a></td><td>ZapSettlerV3 / ZapRouterV3, KSZapValidatorV3Part1</td></tr><tr><td>Limit Order</td><td><a href="../developer-guide/limit-order-api/contracts-and-addresses.md">Contracts &#x26; Addresses</a></td><td>All listed contracts</td></tr><tr><td>KyberCross</td><td><a href="../developer-guide/kybercross-api/contracts-and-addresses.md">Contracts &#x26; Addresses</a></td><td>All listed contracts</td></tr><tr><td>Stop Market</td><td><a href="../user-guide/stop-market/deployment-contracts.md">Deployment Contracts</a></td><td>All listed contracts</td></tr><tr><td>KyberSwap FairFlow</td><td><a href="../user-guide/kyberswap-fairflow/deployment-contracts.md">Deployment Contracts</a></td><td>All listed contracts</td></tr><tr><td>Smart Exit</td><td><a href="../user-guide/smart-exit/deployment-contracts.md">Deployment Contracts</a></td><td>All listed contracts</td></tr></tbody></table>

### Website

[kyberswap.com](https://kyberswap.com/)

### Production systems

The servers, APIs, credentials and internal tools that power KyberSwap.

### Product and user journey

Product issues that could mislead users into losing funds.

## Rewards

Rewards depend on the affected asset, the severity and the potential damage. All rewards are paid in USDC.

### Smart contract rewards

Critical and High rewards are a percentage of the funds at risk.

<table data-search="false"><thead><tr><th width="130.19140625">Severity</th><th>Impact</th><th>Requirement</th><th>Reward</th></tr></thead><tbody><tr><td>Critical</td><td>Direct theft of any user funds, at rest or in motion (excluding unclaimed fees or rewards)</td><td>0.5% or $100,000 of user funds at risk</td><td>10% of funds at risk, up to $5,000</td></tr><tr><td>Critical</td><td>Permanent freezing of funds</td><td>0.5% or $100,000 of user funds at risk</td><td>10% of funds at risk, up to $5,000</td></tr><tr><td>Critical</td><td>Protocol insolvency</td><td>0.5% or $20,000 of user funds at risk</td><td>10% of funds at risk, up to $1,000</td></tr><tr><td>High</td><td>Theft or permanent freezing of unclaimed fees or liquidity mining rewards; temporary freezing of funds</td><td>1% or $5,000 of rewards at risk</td><td>10% of funds at risk, up to $500</td></tr><tr><td>Medium</td><td>Griefing (no profit for the attacker, but damage to users or the protocol)</td><td>High likelihood</td><td>10% of funds at risk, up to $2,000</td></tr><tr><td>Medium</td><td>Griefing</td><td>Medium likelihood</td><td>10% of funds at risk, up to $1,000</td></tr><tr><td>Medium</td><td>Griefing</td><td>Low likelihood</td><td>10% of funds at risk, up to $250</td></tr><tr><td>Medium</td><td>Smart contract unable to operate due to a logic issue</td><td>High likelihood</td><td>$200</td></tr><tr><td>Medium</td><td>Smart contract unable to operate due to a logic issue</td><td>Medium likelihood</td><td>$100</td></tr><tr><td>Low</td><td>Contract fails to deliver promised returns, but doesn't lose value</td><td>High likelihood</td><td>$100</td></tr><tr><td>Low</td><td>Contract fails to deliver promised returns, but doesn't lose value</td><td>Medium likelihood</td><td>$50</td></tr><tr><td>Low</td><td>Contract fails to deliver promised returns, but doesn't lose value</td><td>Low likelihood</td><td>$20</td></tr></tbody></table>

### Website rewards

<table data-search="false"><thead><tr><th width="163.8125">Severity</th><th width="442.08203125">Impact</th><th>Reward</th></tr></thead><tbody><tr><td>Critical</td><td>Malicious HTML, JS or XSS interaction with an already-connected wallet that could lead to loss of funds, such as modifying transaction parameters, substituting contract addresses or submitting malicious transactions</td><td>$5,000</td></tr><tr><td>High</td><td>Persistent injection or modification of static page content without JavaScript, such as HTML injection, replacing text or images, or arbitrary file uploads</td><td>$1,000</td></tr><tr><td>High</td><td>Disabling any UI feature or action on the website</td><td>$500</td></tr><tr><td>High</td><td>Subdomain takeover</td><td>$500</td></tr><tr><td>Medium</td><td>Redirecting users to malicious websites (open redirect)</td><td>$200</td></tr><tr><td>Medium</td><td>SQL injection or clickjacking</td><td>$200</td></tr><tr><td>Low</td><td>Taking over broken or expired outgoing links, such as social media handles</td><td>$200</td></tr></tbody></table>

### Production system rewards

<table data-search="false"><thead><tr><th width="148.76953125">Severity</th><th width="453.68359375">Impact</th><th>Reward</th></tr></thead><tbody><tr><td>Critical</td><td>A leaked API key or account that gives full control of KyberSwap's production system</td><td>$5,000</td></tr><tr><td>Critical</td><td>Taking down <a href="http://kyberswap.com">kyberswap.com</a> without DoS, DDoS or similar attacks</td><td>$500</td></tr><tr><td>Critical</td><td>Triggering malicious on-chain actions from a connected wallet, such as a swap or adding or removing liquidity</td><td>$500</td></tr><tr><td>Critical</td><td>Retrieving sensitive data from a production server, such as database credentials or API secrets</td><td>$200</td></tr><tr><td>Critical</td><td>Running arbitrary system commands on production servers</td><td>$200</td></tr><tr><td>High</td><td>Accessing an internal dashboard to take operational actions, such as whitelisting tokens or changing website banners</td><td>$100</td></tr><tr><td>Low</td><td>Accessing the development environment, such as running system commands or revealing a development API key</td><td>$20</td></tr></tbody></table>

### Product and user journey rewards

<table><thead><tr><th width="142.0078125">Severity</th><th width="466.7578125">Impact</th><th>Reward</th></tr></thead><tbody><tr><td>Critical</td><td>A misleading user journey that could cause unlimited loss of user funds</td><td>$1,000</td></tr><tr><td>High</td><td>Misleading promises in the product UI or product documentation</td><td>$200</td></tr></tbody></table>

### Out of scope

The following do not qualify for a reward:

* Best practice recommendations for smart contracts
* Misconfigured SPF or DMARC records
* Missing HTTP headers without demonstrated impact
* Automated scanner reports without demonstrated impact
* UI or UX best practice recommendations
* Issues already known to the team
* Issues found in third-party services
* Fully AI-generated reports

## How to submit a report

Email your findings to [**security@kyber.network**](mailto:security@kyber.network). A clear report helps the team verify the issue faster.

Include:

* A short title and summary of the issue
* The affected asset, such as a contract address and chain, a URL or a system
* Step-by-step instructions to reproduce the issue
* The impact, including what an attacker could do and how much value is at risk
* Your contact details

For High and Critical findings, include a runnable Foundry proof of concept (PoC).

### What happens after you submit

The team confirms receipt within 7 business days, then reviews the report, assigns a severity level and works on a fix. Rewards are paid in USDC within 7 working days after the fix is confirmed.

## Program rules

### Testing

* Test only on local forks or testnets. Never exploit a bug on mainnet or touch other users' funds.
* Do not run DoS or DDoS attacks, spam or social engineering against the team or users.
* Do not access, change or delete data beyond what is needed to prove the issue.

### Report quality

* Review AI-generated findings against the code by hand before submitting. Fully AI-generated reports are not considered.
* Trace who authorizes a value, not only which struct it sits in. Look for hash or proof checks before describing a field as unconstrained.
* Check existing revert tests and explain why they do not apply.

### Disclosure

* Keep findings private until KyberSwap confirms a fix and gives written permission to disclose.

### Eligibility

* If several people report the same issue, only the first valid report is rewarded.
* Issues already known to the team, or found in third-party services, do not qualify for a reward.
