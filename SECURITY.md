# Security policy

## Reporting a vulnerability

Please do **not** open a public issue or pull request for a security problem.

1. Preferred: use GitHub's **private vulnerability reporting** on the affected repository (the *Security* tab, then *Report a vulnerability*).
2. Otherwise send a direct message to [@yolkoxyz](https://x.com/yolkoxyz) on X. Say only that you have a security report and how to reach you; send the details once we have answered, over a private channel.

We will acknowledge your report as soon as we can and tell you what we plan to do. There is no bug bounty program at this time. We will credit you in the fix if you want that.

## What is in scope

- The Yolko smart contracts deployed on Base (addresses on [yolko.xyz/protocol](https://yolko.xyz/protocol)), the code in the public repositories of this organization, and the REST and Prepare API behind [yolko.xyz](https://yolko.xyz).
- Issues that could lock, steal or misdirect user funds or the stock held in an NFT are the most important.

## Things to know

- The contracts are **not audited**. Treat them accordingly.
- Deployed contracts are not upgradeable. A fix ships as a new set of contracts, and older sets keep working. Tell us if you think the older set needs a warning.
- Please test on a fork or on Base Sepolia, never against other people's funds, and do not run denial-of-service or social engineering attacks.
- Wallet or scanner false positives (for example a warning on a token approval) are not vulnerabilities; tell us anyway if a wallet blocks a normal flow.

## Public disclosure

Give us a reasonable time to fix a confirmed issue before you publish it. We will agree a date with you.
