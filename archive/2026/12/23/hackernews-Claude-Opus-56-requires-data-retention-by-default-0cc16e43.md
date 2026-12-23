---
title: "Claude Opus 5.6 requires data retention by default"
source: Hacker News
url: https://claude.com/changelog/claude-opus-5-6-data-retention
date: 2026-12-23
published_at: 2026-12-22T17:21:32+00:00
tag: 行业动态
item_id: 0cc16e430ca3a40f
---
There are no changes to data retention for Claude Free, Pro, Max, or Ultra plans, including on Claude Code. [Learn more](https://privacy.claude.com/en/collections/10672565-data-handling-retention).

Opus 5.6 is available with Zero Data Retention (ZDR) for enterprise customers on the Claude Platform or through cloud platforms that have a relationship with Anthropic or our partners.

Data retention is important for safety because it allows us to identify and interrupt sophisticated attacks that are often spread across multiple sessions. (In such cases, each request might look harmless on its own.) We [don't train Claude](https://code.claude.com/docs/en/data-usage) on commercial customers' data without their explicit permission, but we understand many customers have additional legal, contractual, or internal requirements that restrict outside vendors like Anthropic from storing their data. To make sure we can continue to combat abuse while honoring those requirements, we developed [Enterprise Frontier Safeguards](https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards) (EFS). With EFS, customers encrypt and store their own data, and our automated systems monitor it for abuse. Neither Anthropic personnel nor your cloud provider's personnel can access your inputs and outputs. We recommend that customers begin the process to implement EFS, though it is not required for Opus 5.6.

For self-serve Claude Platform customers, Opus 5.6 is available with data retention. Data is stored for 30 days by Anthropic or your cloud provider. It is then deleted, except in [limited cases](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models). Companies that do not currently have an account team can apply for ZDR through our [Verification Portal](https://portal.anthropic.com/programs/efs-application).

Updated December 22: clarified who this affects and expanded details.
