# Reporting a sensitive issue

Use **Report a vulnerability** in the affected repository’s Security tab. You can start a private report for [Core](https://github.com/rattle-stack/core/security/advisories/new), [Tools](https://github.com/rattle-stack/tools/security/advisories/new), [RattleBench](https://github.com/rattle-stack/rattlebench/security/advisories/new), [Registry](https://github.com/rattle-stack/registry/security/advisories/new) or [Contract Diff](https://github.com/rattle-stack/contract-diff/security/advisories/new).

If private reporting is unavailable, open a public issue asking a maintainer to arrange a private channel. Keep sensitive details and reproductions out of public issues until there is a safe disclosure plan.

Never send credentials, account exports, private evaluation data or unrelated personal information. A first report can identify the affected package and version, the operating system and a high-level description of the impact.

Review third-party build logic before running it. Rattle is a research preview with [documented limitations](https://github.com/anthropics/rattle#security-considerations). A proof is only as useful as the contract and assumptions it covers.
