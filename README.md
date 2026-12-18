# Audit Portfolio — Teja Nadh

**Solana (Rust/Anchor) & EVM (Solidity) Engineer · Smart Contract Security Researcher**

[GitHub](https://github.com/Tejanadh) · [X (@TEJANadh10)](https://x.com/TEJANadh10) · [LinkedIn](https://linkedin.com/in/teja-nadh-2919062b4) · [Email](mailto:tejanadh927@gmail.com)

---

## Credited Disclosures & Challenges

- **Parad0x Labs (Dark Null)** — Credited **High** severity mint-confusion finding (`GHSA-4fhv-42f8-g5f8`), responsibly disclosed.
- **Neodyme Solana Security Challenges** — Cleared all 5/5 levels.
- **Symbiotic BaseSlasher** — Accounting-desync Foundry repro responsibly disclosed via Cantina (#292) · [Repo](https://github.com/Tejanadh/symbiotic-critical-research)

---

## Public Security Research & PoCs

> All items below are public independent research, PoCs, or regression labs — not paid bounty awards. Privilege requirements, reachability, and maintainer responses are stated honestly.

| Category | Protocol | Chain | Summary | Repo |
|:---:|----------|:---:|---------|:---:|
| **Disclosed** | Symbiotic BaseSlasher | ETH | Foundry accounting repro for `Vault.onSlash` return handling (Cantina #292) | [Repo](https://github.com/Tejanadh/symbiotic-critical-research) |
| **Research** | ERC-4337 EntryPoint v0.8 | ETH | Foundry PoC on `postOp` OOG gas-accounting edge cases vs EIP-4337 §4.3.1 (maintainers confirmed total charge stays bounded by `maxCost` / expected behavior) | [Repo](https://github.com/Tejanadh/entrypoint-poc) |
| **Research** | Kamino / Scope | SOL | Live RPC analysis of derived-oracle `DatedPrice` refresh-time vs source-time lag | [Repo](https://github.com/Tejanadh/kamino-security-research) |
| **Research** | DEXE Governance | ETH | Hardhat repro studying `delegateTokens` / staking guard interaction | [Repo](https://github.com/Tejanadh/dexe-gov-bug-report) |
| **Research** *(privileged)* | 1inch Solana | SOL | Anchor PoC on `rescue_funds_for_order` post-close behavior under whitelisted resolver role | [Repo](https://github.com/Tejanadh/1inch-solana-rescue-theft-research) |
| **Research** *(design)* | Jupiter Lend | SOL | Oracle max-age asymmetry analysis (600s user ops vs 7200s liquidations) | [Repo](https://github.com/Tejanadh/jupiter-lend-oracle-asymmetry) |
| **Research** *(latent)* | Ethena Minting V2 | ETH | `verifyNonce` `uint128` to `uint64` truncation analysis | [Repo](https://github.com/Tejanadh/ethena-nonce-truncation-dos) |
| **Research** | EigenDA | ETH | `confirmBatch` header-trust seam + 59+ fork tests (prod paths fail-closed) | [Repo](https://github.com/Tejanadh/eigenda-security-research) |
| **Research** | Hyperbridge | Multi | Offline sims on decimal-scaling / replay / fee hypotheses | [Repo](https://github.com/Tejanadh/hyperbridge-security-research) |
| **Verified Safe** | Base L1 — Azul | ETH | `AggregateVerifier` multi-proof census — 23 mainnet-fork tests confirm fail-closed | [Repo](https://github.com/Tejanadh/azul-multi-proof-analysis) |
| **Lab** | Anchor Vault & Circom ZK | SOL / ZK | Intentionally vulnerable v0 vs patched v1 exploit & regression suites | [Anchor](https://github.com/Tejanadh/anchor-vault-killbox) · [Circom](https://github.com/Tejanadh/underconstrained-killbox) |

---

## Methodology

1. **Money map before line-hunting** — trace every balance, share, and authority boundary before reading helper code.
2. **Root cause over scanner output** — isolate the exact source line and broken invariant.
3. **Deterministic PoC** — Foundry / Anchor tests against real code on a live RPC or mainnet fork.
4. **Honest severity** — privilege, reachability, and maintainer intent stated up front.
5. **Negative results count** — verified fail-closed paths are documented rather than discarded.

See [`REPORT_TEMPLATE.md`](./REPORT_TEMPLATE.md) for report format.

---

## Contact

Open to remote **Protocol / Smart Contract Engineer** and **Security Researcher** roles (full-time, contract, or internship). Reach me at [tejanadh927@gmail.com](mailto:tejanadh927@gmail.com) or [@TEJANadh10](https://x.com/TEJANadh10).
