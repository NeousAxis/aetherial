# First Task: The Vote Token Skeleton

> **This is the pinned task. Grab it, comment, build.**

## The task

Design and draft the **smart contract skeleton** for the **vote token**, with the verification of unique humans at its core.

Ætherial lets people set their terms to AI companies. Those terms are voted on, so the vote must be fair: **one person, one vote**. It must never be possible to buy votes.

## What the skeleton must do

1. **Grant the vote token only to a verified unique person**, not already registered. No biometric data leaves the device.
2. **Enforce one person, one vote**, whatever the person owns or contributes.
3. **Make the vote token impossible to spend, sell or transfer.**
4. **Make it impossible to burn.** Only the value token is burned.
5. **Make votes verifiable without exposing people.** Anyone can check that a registration is valid and counted once, without learning who it belongs to.

## Constraints

- **Build on an existing network** (for example Base). No new chain.
- **Use existing tools** where possible (OpenZeppelin, Gnosis Safe, Snapshot).
- **Reuse an existing way to verify unique humans** if one has proven itself. Compare the options before writing anything new.

## How to grab this task

1. Comment on the issue: "I'm taking this", with your background.
2. Propose your approach: which verification system, which contract structure.
3. Open a draft pull request with the skeleton.
4. The community reviews, debates and merges.

## Why this task

Our terms only carry weight if everyone recognises the vote behind them. The other first piece of work is **the script** (recording, on-device filtering, consent), described in the [whitepaper](whitepaper.md). If you prefer to work on it, open an issue.

---

*This task is public. It is decided collectively by the community.*
