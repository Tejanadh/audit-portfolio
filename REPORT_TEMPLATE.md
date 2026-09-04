# [Severity] — [Protocol] — [One-line title]

**Researcher:** Tejanadh · **Date:** YYYY-MM-DD · **Target:** `repo @ commit`
**Chain:** Ethereum / Solana · **Component:** `Contract.sol` / `program.rs`

---

## Summary

One paragraph, plain language: what the bug is and why it matters. State the affected function(s) and the actor who triggers it.

## Severity

**[Critical / High / Medium / Low / Informational]**

- **Impact:** what is lost or broken, quantified where possible.
- **Likelihood / privilege:** who can trigger it, what preconditions are required, and whether it is exploitable *today*.
- Severity is argued, not asserted — the reasoning above justifies the label.

## Root Cause

The exact source location and the invariant that breaks.

```solidity
// Contract.sol:LNN
// the offending line, with a one-line note on the broken assumption
```

## Impact

Concrete consequence. Who is affected, scope of damage, and a worked example with numbers.

## Proof of Concept

A deterministic test against the real implementation (live RPC / mainnet fork — not a reimplemented formula).

```solidity
function test_poc() public {
    // setup on fork
    // trigger
    // assert the broken invariant
}
```

```
$ forge test --match-test test_poc -vv
[PASS] ...   <- actual output
```

## Recommendation

The minimal change that eliminates the root cause.

```diff
- vulnerable line
+ fixed line
```

## Differentiation (if near a known issue)

If a related issue is already public, state the different root cause / function / failure point and why the known fix does not cover this.
