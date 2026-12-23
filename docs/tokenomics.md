# The Ætherial Tokenomics

Ætherial rests on **two tokens** with distinct but complementary roles. This separation (option B) prevents speculation on one side from contaminating the governance of the other.

---

## Overview

```
┌─────────────────────────────────────────────────────────────┐
│  CONSUMER (the person)                                        │
│  uses the software → produces data (consented)               │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  RT — RESONANCE  (contribution + governance token)           │
│  issued at each contribution · 1 person = 1 vote · not      │
│  spendable · represents the share and the right of citizenship│
└──────────────────────────┬──────────────────────────────────┘
                           ↓  (the data is sold)
┌─────────────────────────────────────────────────────────────┐
│  THE FUND  (the real collateral)                              │
│  data-sale revenue  +  GOLD (store of value)                 │
└──────────────────────────┬──────────────────────────────────┘
                           ↓  (the fund backs)
┌─────────────────────────────────────────────────────────────┐
│  VT — VALUE  (income + exchange token)                       │
│  backed by the fund · exchangeable for real currency ·       │
│  later spendable in the real world · the income              │
└─────────────────────────────────────────────────────────────┘
```

---

## Token 1 — RT "Resonance": contribution + governance

**Role.** RT is the **contribution** and **governance** token. It materializes each person's participation in the commons.

**Attributes:**
- **Issued** at each data contribution (proof of contribution — not proof of work).
- **Grants the right to vote** in the DAO: **1 person = 1 vote** (never 1 token = 1 vote — otherwise the rich capture the system).
- **Not directly spendable**: RT is not a currency, it is each person's share and right of citizenship.
- **Traceable**: each contribution is visible (transparency), under explicit consent.

**What RT represents:** the person's resonance — everything they bring to the cycle (data, culture, validation, works).

**The identity anchor.** The vote token is granted at registration, because **identity is already data**. But the system **does not sell the name** — it sells a **demographic profile** (sex, age, place of birth, nationality). So the vote is anchored to identity (guaranteeing "1 person = 1 vote"), while what is sold is an anonymized profile, not a named identity. This is the mechanism that resolves the capture problem: the rich cannot buy more votes, because the vote is tied to verified unique humanity, not to capital.

---

## Token 2 — VT "Value": income + exchange

**Role.** VT is the **value** and **exchange** token. It is the income members receive, and the asset that circulates in the real world.

**Attributes:**
- **Backed by a real fund** (the collateral) — see below.
- **Exchangeable** for a real currency (fiat).
- **Spendable** in the real world (long-term goal).
- **Represents the income**: it is what each member receives.

**What VT represents:** the value the world harvests from AI, materialized in a tangible asset.

---

## The fund and the collateral

The fund that backs VT holds **two pillars**:

### Pillar 1 — Data revenue (the flow)
The contributed and sold data generates **recurring revenue**. This flow finances the income payment and nourishes the fund.

### Pillar 2 — Gold (the stock)
Gold serves as a **stable store of value** and tangible collateral. It brings:
- **Stability** — a value that survives crises.
- **Credibility** — a tangible asset, not just a promise.
- **Independence** — it does not depend on a single currency.

**Limits of gold to know:** gold does not pay interest (unlike data revenue), it has its own volatility, and its storage security is a concern. So **gold is a complement to the collateral, not the only pillar** — data revenue is the flow, gold is the stock.

### VT backing mechanisms
The fund backs VT through three combined levers:
1. **Buyback** — the reserve buys back VT → supports the price, reduces supply.
2. **Buyback floor** — a guaranteed floor price by the reserve.
3. **Yield** — a share of revenue returned to VT holders.

---

## The complete loop

```
1. The person contributes their data (explicit consent)
        ↓
2. RT issued (contribution + governance)
        ↓
3. The data, valued according to the DAO grid, is sold to AI actors
        ↓
4. The revenue collected enters the fund (flow) + gold (stock)
        ↓
5. The fund backs VT
        ↓
6. VT is paid to members → income, exchangeable, spendable
        ↓
7. Original creators receive ON TOP a premium
```

**Value flows in both directions:** from the world to AI (the material), from AI to the world (the income).

---

## Governance — the DAO

- **1 person = 1 vote** (not 1 token = 1 vote).
- The DAO votes: the valuation grid, data sales, fund management, distribution, emission rate.
- **Proposals and on-chain vote**: members propose, deliberate, vote.
- **Anti-capture safeguard**: no company, no state, no elite can hold a disproportionate share.

**Built on an existing blockchain.** Ætherial does not invent a new chain. It builds on an existing L2 (e.g. Base) and existing DAO tooling (ERC-20 tokens, Gnosis Safe, Snapshot). The real innovation is **"1 person = 1 vote" + proof of humanity**, not the chain itself. The chain is infrastructure; the governance mechanism is the invention.

---

## Consent and transparency

Ætherial is **not anonymous** — it is a **transparent and consented** system:

> You use the system → you accept that your data is used and traceable (for transparency). Otherwise, no income.

The protection does not come from anonymity but from:
1. **Explicit consent** — you know what you give.
2. **Assumed traceability** — everyone sees what their data is worth (the anti-plunder).
3. **DAO governance** — those who decide are the members.

The trade-off is real: **less anonymity, more trust and transparency.** This is an assumed choice.

**The demographic profile is sold, not the name.** The data that is contributed and sold is a **demographic profile** (sex, age, place of birth, nationality) — anonymized, without name. The identity (name, biometrics) is used only to grant the vote token and is **never sold**. So "anonymized" means "without name", not "inviolable" — demographic attributes can still be re-identified through cross-referencing. This is stated honestly.

---

## Open questions (to be decided by the DAO)

These structural decisions remain open — they will be decided collectively:

1. **VT stable or floating?** Backed by gold + revenue, VT could aim for a stable value (like a stablecoin) or float according to demand.
2. **How is VT obtained?** Paid directly by the fund (basic income), or converted from RT (the contribution decides the amount)?
3. **The valuation grid** — see [valuation-grid.md](valuation-grid.md). This is the crux: how do we price a click, a work, a piece of data?

---

*The tokenomics is public. It evolves through the collective decision of the DAO.*