# First Task — The Vote Token Skeleton

> **This is the pinned task. Grab it, comment, build.**

---

## The task

Design and draft the **smart contract skeleton** for the **vote token**, with the proof-of-humanity mechanism at its core.

This is the heart of Ætherial's innovation: **"1 person = 1 vote"** — a governance token that cannot be captured by capital, because the vote is anchored to verified unique humanity, not to holdings.

## What the skeleton must do

1. **Mint the vote token only upon proof of humanity** — a zero-knowledge proof that the registrant is one unique human, not already enrolled. No biometric data leaves the device.
2. **Enforce 1 person = 1 vote** — each verified human gets exactly one vote, regardless of how much they hold or contribute.
3. **Make the vote token non-spendable** — it is a citizenship token, not a currency. It cannot be transferred as payment.
4. **Make it never burnable** — the vote token is never burned. Only the value token is burned.
5. **Keep it traceable** — each registration is visible on-chain, under explicit consent.

## Constraints

- **Build on an existing L2** (e.g. Base) — no new chain.
- **Use existing tooling** where possible (ERC-20 base, OpenZeppelin, Gnosis Safe, Snapshot).
- **The proof of humanity is the only novel part** — everything else should reuse proven patterns.

## How to grab this task

1. Comment on this issue: "I'm taking this" + your background (dev / crypto / security / privacy).
2. Propose your approach in a comment (which ZK proof system, which contract structure).
3. Open a draft PR with the skeleton.
4. The DAO reviews, debates, and merges.

## Why this first

Because everything else — the value token, the burn grid, the valuation grid, the income — depends on this one mechanism working. If "1 person = 1 vote" is solid, the rest can be built on top. If it's not, nothing else matters.

---

*This task is public. It is decided collectively by the DAO.*