# Contributing

Thank you for helping. Bug reports, documentation fixes, SDK and agent-skill improvements and test cases are all welcome.

## How the repositories work

The public repositories here are **mirrors** of Yolko's private source repository. A pull request is reviewed in the public repository, then carried over into the source repository by a maintainer, and the pull request is closed with a link to that commit. You are credited with `Co-authored-by` in the next release. We do not merge pull requests directly into a mirror, because the next release would overwrite them.

## Before you open a pull request

- Open an issue first for anything larger than a typo or a small fix, so we can say early whether it fits.
- Keep a pull request to one change. Describe what it changes and how you checked it (tests you ran, a Base fork or Sepolia transaction).
- Match the style of the file you edit; run the repository's tests and linter if it has them.
- Sign off every commit (`git commit -s`). This certifies the [Developer Certificate of Origin](https://developercertificate.org/): you wrote the change or have the right to submit it under the repository's license (MIT).

## What we cannot take

- Changes to deployed contract behavior. Deployed contracts are not upgradeable; a contract change would only apply to a future set of contracts and needs an issue and a design discussion first.
- Changes that add tracking, third-party calls or secrets to any example or skill.
- Security reports. See [SECURITY](SECURITY.md).

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
