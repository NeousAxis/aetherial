# The Data Valuation Grid — Base Proposal

> **Status: PROPOSAL.** This grid is a starting point invented to kickstart the discussion. It is submitted to the DAO, which debates, votes on, and adjusts it. Nothing is fixed — this is precisely the object of collective governance.

---

## The principle

The value of a data contribution reflects the **resonance** it carries — how much it "brings to life" common matter. A work carries more resonance than a click. A scientific contribution carries more than social data.

The grid therefore proposes:

```
value = base_value  ×  quality_multiplier  ×  rarity_multiplier
        ×  consent_multiplier  ×  demand_factor
```

Each component is **voted on by the DAO**. The values below are starting proposals.

---

## 1. Contribution categories and their base value

| Category | Examples | Base value (PR) | Logic |
|---|---|---:|---|
| **Passive usage data** | clicks, browsing, behavior | **1** | Low unit value, large volume |
| **Social / relational data** | connections, interactions | **5** | Medium value |
| **Contextual data** | location, environment | **10** | Medium value, privacy-sensitive |
| **Technical creations** | code, software, tools | **50** | High value |
| **Scientific / philosophical creations** | research, theories, knowledge | **100** | High value |
| **Artistic creations** | art, music, writing, image | **100** | High value |

*PR = "resonance point", a neutral unit that the DAO converts into tokens (RT/VT).*

**Important note — identity data vs contribution data:** the biometric data used for **registration** (identity) **is not a sold contribution**. It serves only to prove "one unique human, not already enrolled" and to grant the vote token. Only **contribution** data (those in the table) are valued and sold. This distinction is a major ethical safeguard.

**The demographic profile.** What is sold is a **demographic profile** drawn from the fields of the person's ID — sex, age, place of birth, nationality — but **without the name**. So the data contributed is anonymized (no name), yet still traceable (for transparency). "Anonymized" means "without name", not "inviolable" — demographic attributes can still be re-identified through cross-referencing. This is stated honestly.

---

## 2. The multipliers

### Quality multiplier (×1 to ×5)
Reflects the quality and uniqueness of the contribution.
- ×1 — standard contribution.
- ×2 — careful, verified contribution.
- ×3 — original, good-quality contribution.
- ×4 — remarkable contribution.
- ×5 — exceptional contribution.

### Rarity multiplier (×1 to ×3)
Reflects rarity / uniqueness.
- ×1 — common, abundant.
- ×2 — uncommon.
- ×3 — rare or unique.

### Consent multiplier (×1 to ×2)
Reflects the extent of explicit consent.
- ×1 — standard consent (use for AI training).
- ×2 — extended consent (broad use, multiple resale).

### Demand factor (×0.5 to ×3)
Reflects market demand (piloted by the DAO, not by the market alone).
- ×0.5 — low demand.
- ×1 — standard demand.
- ×3 — high demand.

---

## 3. Calculation example

> An original illustration, high quality, rare, with extended consent, in high demand:

```
value = 100 (artistic base)
       × 4  (remarkable quality)
       × 3  (unique rarity)
       × 2  (extended consent)
       × 3  (high demand)
       = 7,200 PR
```

> A standard click, standard quality, common, standard consent, standard demand:

```
value = 1 × 1 × 1 × 1 × 1 = 1 PR
```

---

## 4. The DAO decision mechanism

The DAO holds power over the grid:

1. **Vote on base values** — the categories and their initial values.
2. **Vote on multipliers** — the ranges and rules.
3. **Adjustment by market feedback** — the DAO observes real sales and adjusts the grid.
4. **Proposal of new categories** — new types of contribution can be added.
5. **Full transparency** — every decision is public and on-chain.

**Safeguard:** the grid cannot be captured by a single actor. Any change goes through a DAO vote, with a quorum and a reflection delay (to avoid impulsive decisions).

---

## 5. What remains to be decided (honestly)

This grid is a **sketch**. Several open questions:

1. **Are PR directly convertible into VT**, or do they pass through the fund?
2. **How to verify "quality" and "rarity"** without centralization or surveillance? (Lead: zero-knowledge proof + peer evaluation.)
3. **Is the demand factor piloted by the DAO or by the market?** (Tension between transparency and market reality.)
4. **Should the grid be global** (same values everywhere) or **local** (adjusted by region)?
5. **How to prevent grid pollution** (fake contributions to multiply PR)? (Lead: proof of uniqueness + reputation.)

---

*This grid is a proposal. Its final value is the one the DAO will give it.*