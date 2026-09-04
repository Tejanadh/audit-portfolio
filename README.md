<h1 align="center">🔐 Audit Portfolio — Tejanadh</h1>
<p align="center"><b>Independent Smart Contract Security Researcher · Solana + Ethereum</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Foundry-1C1C1C" />
  <img src="https://img.shields.io/badge/Anchor-512BD4" />
  <img src="https://img.shields.io/badge/Open%20to-Auditor%20%2F%20Researcher%20roles-2ea44f" />
</p>

<p align="center">
  <a href="https://x.com/TEJANadh10">Twitter / X</a> ·
  <a href="https://linkedin.com/in/teja-nadh-2919062b4">LinkedIn</a> ·
  <a href="mailto:tejanadh927@gmail.com">Email</a> ·
  <a href="https://github.com/Tejanadh">GitHub</a>
</p>

---

## 👋 About

Independent security researcher working across **Solana (Rust/Anchor)** and **Ethereum (Solidity)**. I focus on the places bugs actually live: **oracle liveness, async vault accounting, lending/liquidation math, restaking and bridge money-paths, and account abstraction.**

My bar for a report is simple: a **source-level root cause**, a **deterministic PoC** (live RPC or mainnet fork — never a staged log), and **honest severity** with privilege and reachability stated up front. I document verified-safe results too, because ruling a path out is worth as much as breaking it.

**Languages:** Rust · Solidity · C
**Tooling:** Foundry · Anchor · Hardhat · `solana-test-validator` · Echidna · mainnet/devnet forks
**Focus:** Oracles & liveness · Lending / liquidation · Restaking · Governance · ERC-4337 · Bridges · Data availability

---

## 🎯 Independent Security Research

> Severity is **research framing**, not a payout decision — privilege and current exploitability are stated in each report. Work under active embargo is withheld until publication is permitted.

| Severity | Protocol | Chain | Finding | PoC / Writeup |
|:---:|----------|:---:|---------|:---:|
| 🔴 **Critical** | ERC-4337 EntryPoint v0.8 | ETH | Paymaster charged for `postOp` OOG overhead beyond `paymasterPostOpGasLimit` (EIP-4337 §4.3.1) — drains even with empty `postOp` | [Repo](https://github.com/Tejanadh/entrypoint-poc) · [Fix PR](https://github.com/Tejanadh/account-abstraction/pull/1) |
| 🟠 **High** | Kamino / Scope | SOL | Derived oracles stamp `DatedPrice` with refresh-time `Clock`, not source time — defeats KLend age checks after a permissionless refresh | [Repo](https://github.com/Tejanadh/kamino-security-research) |
| 🟠 **High** | DEXE Governance | ETH | `delegateTokens` missing the `ifNotStaken` guard → stake + delegate double-use of voting power | [Repo](https://github.com/Tejanadh/dexe-gov-bug-report) |
| 🟠 **High** | Symbiotic BaseSlasher | ETH | Slash path ignores `Vault.onSlash` return → phantom cumulative slash / shared-vault desync *(disclosed via Cantina #292)* | [Repo](https://github.com/Tejanadh/symbiotic-critical-research) |
| 🟠 **High** *(privileged)* | 1inch Solana | SOL | `rescue_funds_for_order` issues after order close — requires whitelisted resolver | [Repo](https://github.com/Tejanadh/1inch-solana-rescue-theft-research) |
| 🟡 **Med–High** | Jupiter Lend | SOL | Asymmetric oracle max-age: user ops fail at 600s while liquidations continue to 7200s | [Repo](https://github.com/Tejanadh/jupiter-lend-oracle-asymmetry) |
| 🟡 **Medium** *(latent)* | Ethena Minting V2 | ETH | `verifyNonce` truncates `uint128`→`uint64` — `N` and `N+2^64` collide | [Repo](https://github.com/Tejanadh/ethena-nonce-truncation-dos) |
| 🔵 **Research** | EigenDA | ETH | `confirmBatch` header-trust seam + cert/orbit census — 59+ fork tests, prod paths fail-closed | [Repo](https://github.com/Tejanadh/eigenda-security-research) |
| 🔵 **Research** | Hyperbridge | Multi | Decimal-scaling / replay / fee / timeout hypotheses (offline sims, not claimed as prod criticals) | [Repo](https://github.com/Tejanadh/hyperbridge-security-research) |
| 🟢 **Verified safe** | Base L1 — Azul | ETH | `AggregateVerifier` multi-proof census — 23 mainnet-fork tests confirm fail-closed; no vuln disclosed | [Repo](https://github.com/Tejanadh/azul-multi-proof-analysis) |

<sub>🔴 Critical · 🟠 High · 🟡 Medium · 🔵 Research/Informational · 🟢 Verified-safe</sub>

---

## 🏅 Recognition & Disclosures

- **Symbiotic** — accounting-desync finding **responsibly disclosed via Cantina (#292)**.
- **ERC-4337 EntryPoint** — reproduced an EIP-spec-violating paymaster overcharge with a **fix PR** and cross-checked against the **Safe 4337 Module**.
- Active participant in **Immunefi audit competitions** and **private coordinated-disclosure** programs (embargoed findings published once results are public).

---

## 🧭 Methodology

1. **Money map before line-hunting** — what each total claims to be, who writes it, whether backing is locked.
2. **Root cause, not tool output** — the exact source line and the invariant it breaks.
3. **Deterministic PoC** — Foundry / Anchor tests against the *real* implementation on a live RPC or mainnet fork; no reimplemented formulas, no staged success logs.
4. **Severity discipline** — privilege required, reachability, and whether it is exploitable *today* are stated explicitly.
5. **Negative results are results** — a verified fail-closed path is documented, not discarded.

---

## 📄 Deliverables

Each engagement ships with:

- A structured Markdown report — root cause, impact, severity rationale, and a minimal fix.
- A runnable PoC (`forge test` / `anchor test`) that reproduces the issue against real code.
- A fixes-review pass once patches land.

See [`REPORT_TEMPLATE.md`](./REPORT_TEMPLATE.md) for the format I deliver in.

---

## 🤝 Engagement

**Open to:** remote **Smart Contract Security Researcher / Auditor** roles — full-time, part-time, or internship — and independent audit engagements.

Best fit: teams that value reproducible PoCs and honest severity over volume. Reach me by [email](mailto:tejanadh927@gmail.com) or [Twitter/X](https://x.com/TEJANadh10).

<sub>Responsible disclosure first. Everything public here is either already reported or explicitly safe to publish.</sub>
