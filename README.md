# Multiplicity-Believability Framework (MBF)

A two-stage framework for scoring campaign spread potential and believability before launch. Designed for marketers, creators, and founders who want to identify weaknesses in a campaign idea before spending budget.

MBF separates **spread** (how far content travels) from **belief** (whether audiences trust it) — two mechanisms most engagement models conflate. It is used as a **pre-campaign scoring rubric**, not a predictive calculator. The output is a pattern of scores that reveals your weakest variable, not a number that predicts views.

---

## The Formula

### Stage 1 — Spread Potential (SP)

$$SP = EI \times (M_n + M_e) \times V \times A$$

How far the content can physically travel given its emotional charge, source volume, visual quality, and distribution conditions.

---

### Stage 2 — Believability (B)

$$B = M_d \times TF \times SC \times (1 - O_p)$$

Whether audiences accept the content as credible. This is where engineered campaigns most commonly fail — high spread potential is wasted if the staging is visible or the message is unclear.

---

### Stage 3 — Engagement (E)

$$E = SP \times B$$

Spread potential combined with believability. A campaign can have high SP and low B (fake things that go viral but don't convert) or high B and low SP (trusted content that doesn't travel). Both failure modes are visible here.

---

### Stage 4 — Sales / Marketing Value (S)

$$S = E \times BR \times CR \times TF \times AR$$

Engagement converted to commercial value. TF appears again because trust affects purchase decisions through a different mechanism than it affects spread.

---

### Stage 5 — ROI

$$ROI = \frac{S - C}{C}$$

Where $C$ is total campaign cost.

---

## Variable Reference

| Symbol | Variable | Range | Definition |
|---|---|---|---|
| $EI$ | Event Impact | 1–10 | Emotional charge and scroll-stopping power of the core moment. Ask: would a stranger stop and share? |
| $M_n$ | Natural Multiplicity | 1–10 or raw count | Real, unplanned sources — organic witnesses, user-generated recordings, unprompted reactions |
| $M_e$ | Engineered Multiplicity | 1–10 or raw count | Deliberately seeded sources — planned camera angles, influencer placements, designed user interactions |
| $M_d$ | Source Diversity | 0–1.5 | How varied engineered sources appear. Different people, formats, locations, and contexts score high. Identical clips from coordinated accounts score low |
| $V$ | Visual Strength | 1–10 | Shareability and authenticity of the media. Raw phone video typically scores higher than polished production |
| $A$ | Amplification | 1–10 | Platform timing, algorithm conditions, and media pickup. Posting during peak event buzz scores high |
| $TF$ | Trust Factor | 0–1 | Perceived authenticity. Drops if staging is visible. Drops again in Stage 4 if brand association feels forced |
| $SC$ | Signal Clarity | 0–1 | How instantly the story is understood without context. If someone needs an explanation to get it, it won't spread |
| $O_p$ | Overreach Penalty | 0–0.5 | Penalty for visible over-engineering. Too-coordinated posts, unnatural clustering, or obvious astroturfing applies a direct reduction to B |
| $BR$ | Brand Relevance | 0–2 | How naturally the brand fits the story. Nissan as the tough flood car scores high. A luxury brand forcing its way into a crisis scores low |
| $CR$ | Conversion Rate | 0.005–0.05 | Percentage of engaged audience that buys or takes action. Real benchmarks: Share a Coke ~2% U.S. sales lift; Red Bull Stratos ~7% U.S. sales growth in following months |
| $AR$ | Audience Receptivity | 0–2 | How primed the audience is to receive this type of content at this moment. Same campaign during a crisis vs. a calm news cycle produces very different results |
| $C$ | Campaign Cost | currency | Total spend including production, seeding, and media |

---

## Key Relationships: SF and M_e

**SF (Seeding Factor)** is not a formula variable — it is the upstream input mechanism that generates $M_e$.

SF refers to the deliberate design decision that creates engineered multiplicity: a bottle cap that requires two bottles to open (Friendly Twist), a name-personalised product (Share a Coke), a brand-gifted moment (Nissan flood driver), or a live stunt (Red Bull Stratos).

The quality of SF determines the ceiling of $M_e$. A high-SF design generates many varied, organic-feeling interactions automatically. A low-SF design requires manual seeding of every source.

> When planning a campaign, design SF first. $M_e$ and $M_d$ follow from it.

---

## Constraint Table

Variables in MBF are not fully independent. Increasing one variable can silently reduce another. Check this table before finalising your scores.

| If this variable is high... | Monitor this variable | Why |
|---|---|---|
| $M_e$ | $O_p$ | More engineered sources increase the risk of visible coordination |
| $V$ (very high production quality) | $TF$ | Overly polished content reads as advertising, not reality |
| $A$ (aggressive early amplification) | $TF$ | Audiences sense content being pushed; trust drops |
| $M_e$ without $M_d$ | $B$ | Volume without diversity looks staged. B collapses |

---

## Quick Reference for AI and Analysts

```
MBF — Multiplicity-Believability Framework

SP  = EI × (Mn + Me) × V × A
B   = Md × TF × SC × (1 - Op)
E   = SP × B
S   = E × BR × CR × TF × AR
ROI = (S - C) / C

Variables:
EI  — Event Impact         [1–10]
Mn  — Natural Multiplicity  [1–10 or count]
Me  — Engineered Multiplicity [1–10 or count]
Md  — Source Diversity      [0–1.5]
V   — Visual Strength       [1–10]
A   — Amplification         [1–10]
TF  — Trust Factor          [0–1]
SC  — Signal Clarity        [0–1]
Op  — Overreach Penalty     [0–0.5]
BR  — Brand Relevance       [0–2]
CR  — Conversion Rate       [0.005–0.05]
AR  — Audience Receptivity  [0–2]
C   — Campaign Cost         [currency]

Note: SF (Seeding Factor) is the upstream design mechanism
that generates Me. It is not a formula variable.
```

---

## Worked Example: Friendly Twist (Coca-Cola, 2013)

Coca-Cola distributed bottles in Colombia whose caps could only be opened by connecting with another bottle, physically forcing strangers to interact.

| Variable | Score | Reasoning |
|---|---|---|
| $EI$ | 7 | Warm and surprising, not dramatic. Emotionally resonant but not crisis-level |
| $M_n$ | 3 | Few organic witnesses; the interaction required being present |
| $M_e$ | 9 | Millions of bottles distributed; every cap was a seeded interaction point |
| $M_d$ | 1.4 | Each interaction was a different person, place, and moment — high natural diversity despite engineered trigger |
| $V$ | 8 | Genuine human moments captured on video; felt real despite brand involvement |
| $A$ | 7 | Strong media pickup; Cannes recognition amplified reach |
| $TF$ | 0.85 | Mechanism was transparent and playful; audiences accepted the engineering |
| $SC$ | 0.95 | Instantly legible — you see two strangers open a bottle together and understand everything |
| $O_p$ | 0.05 | Minimal overreach risk; the interaction itself was real even if triggered by design |
| $BR$ | 1.8 | Happiness and human connection are Coca-Cola's core brand territory |
| $CR$ | 0.03 | Conservative estimate; campaign contributed to measurable sales lift in market |
| $AR$ | 1.5 | Content designed to resonate regardless of news cycle; high baseline receptivity |

**SP** = 7 × (3 + 9) × 8 × 7 = **4,704**

**B** = 1.4 × 0.85 × 0.95 × (1 − 0.05) = **1.07**

**E** = 4,704 × 1.07 ≈ **5,033**

**Weakest link:** $M_n$ — the campaign had almost no organic discovery layer outside the engineered moment. The high $M_d$ compensated, but a natural amplification trigger (a public location, a shareable hashtag, a real event) would have significantly increased E.

---

## How to Use MBF as a Pre-Campaign Rubric

MBF is not a predictive calculator. It is a structured decision tool. Use it as follows:

**1. Score your campaign before launch.** Rate each variable honestly using the ranges in the Variable Reference table. Write one sentence of reasoning for each score.

**2. Find the weakest link.** The formula is multiplicative — a low score on any one variable drags the entire output down. The variable that would most improve E if doubled is your priority to fix.

**3. Check the Constraint Table.** Identify which high scores are silently suppressing other variables. Adjust before finalising.

**4. Make a go/no-go call.** If $TF < 0.4$, the staging is too visible — redesign before launch. If $SC < 0.3$, the message requires explanation — it will not spread without intervention. If $O_p > 0.4$, the coordination is too visible — reduce $M_e$ or increase $M_d$.

**5. Calibrate with a known campaign first.** Score one campaign you already know the outcome of (Friendly Twist, Red Bull Stratos, Share a Coke) before applying MBF to a live campaign. When your scores reflect the known outcome, your calibration is reliable.

---

## Changelog

- **v1.0** — Initial framework: SP, B, E, S, ROI structure with core variables
- **v1.1** — Added $AR$ (Audience Receptivity) to Sales layer; added Constraint Table
- **v1.2** — Clarified SF as upstream input mechanism, not formula variable; added Friendly Twist worked example; standardised variable naming throughout

---

## License

This framework is published for reference and research use. If you apply, extend, or build on MBF, attribution to this repository is appreciated.
