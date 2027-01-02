<p align="center"><img src="https://raw.githubusercontent.com/countheld/.github/main/profile/logo.svg" alt="Countheld logo: a one-eyed tape measure" width="160"></p>

<h1 align="center">Count what is held, on Stellar</h1>

[![Built for Stellar](https://img.shields.io/badge/built%20for-Stellar-000000?logo=stellar&logoColor=white)](https://stellar.org)
[![Soroban](https://img.shields.io/badge/reads-Soroban%20vaults-7B61FF)](https://developers.stellar.org/docs/build/smart-contracts/overview)
[![Documentation](https://img.shields.io/badge/read-documentation-blue)](https://github.com/countheld/checker#readme)
[![Live page](https://img.shields.io/badge/see-the%20live%20page-brightgreen)](https://countheld.github.io/site/)

**Before you trust a vault's numbers, see what the chain can account for.**

**Countheld** reads what a **Stellar** vault says it holds, looks for that money on chain, and shows how much it can
see, how much it cannot, and where each number comes from.

## Why this exists

A vault takes people's money and invests it, and its contract reports a total. Sometimes the contract works that total
out itself. For some vaults a person types in part or all of it. From the outside the two look the same, and it is just
as hard to tell who could stop a withdrawal or move the money.

## What you get

- **How much of each total can be seen**, and where: in the vault, in the wallets it names, in lending pools.
- **Who can stop withdrawals, send the money out, set the total, change the fee or replace the code**, and how many
  signatures that takes, for the versions of code that have been read. A power is not a sign that anyone will use it.
- **Links to the sources** for where each total comes from, so you can open them and disagree.
- **A page anyone can read**, with no account and no wallet, and the same figures as a file for other programs.

It is **not** proof of solvency or of reserves, not a security audit, not a promise that money is safe, and not advice.

### **[See the live page](https://countheld.github.io/site/)**

It is for people about to put money into a Stellar vault, for wallets and apps that offer vaults, and for sites that
publish vault totals.

## The three parts

| Repository | What it is |
|---|---|
| **[checker](https://github.com/countheld/checker)** | reads each vault on Stellar and looks for its money, written in Go |
| **[registry](https://github.com/countheld/registry)** | the public list of vaults, with a source for every claim |
| **[site](https://github.com/countheld/site)** | the live page, read again once a day, written in Go |

**Documentation:** [How to read a vault page](https://countheld.github.io/site/guide/) ·
[Why it exists](https://github.com/countheld/checker#why-this-exists) ·
[What is covered](https://github.com/countheld/checker#what-is-covered) ·
[What it shows](https://github.com/countheld/checker#what-it-shows) ·
[Who can change a vault](https://github.com/countheld/checker#who-can-change-it) ·
[What it cannot see](https://github.com/countheld/checker#what-it-cannot-see) ·
[The second check](https://github.com/countheld/checker/blob/main/docs/second-check.md) ·
[What gets listed](https://github.com/countheld/registry#what-gets-listed) ·
[Correct something](https://github.com/countheld/registry#something-wrong)

Read only: no keys, no signing, no sending. Early, and not audited. "Not shown" does not mean the money is gone, and
nothing here is financial advice.
