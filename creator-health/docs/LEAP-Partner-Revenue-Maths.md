# LEAP partner agency revenue
## How the figure on the Stay Social daily card is worked out

Reference spec. November 2026.

Source of truth in code: `creator-health/lib/partner.mjs`.

---

## 1. WHAT THIS IS

**This is the partner agency card, not a coach wage card. The two are different
and must not be mixed up.**

LEAP is the registered TikTok LIVE agency. A **partner agency** recruits and
manages its own creators, who stay contractually under LEAP's registration, and
LEAP provides the infrastructure, Backstage access, payment processing and
compliance. LEAP collects the money from TikTok and settles a share of it
monthly.

So:

- A **coach** is paid a wage plus a small unlocked slice of LEAP's incremental
  incentive.
- A **partner** is paid a **share of the agency revenue their own creators
  generate**, and pays its own staff out of it.

Stay Social is a partner agency. Everything below is the partner formula.

**Nothing on the card is net of anything.** The agreement puts Corporation Tax,
VAT and statutory deductions ahead of settlement, so every figure is before tax
and the card is required to say so.

---

## 2. THE FORMULA

```
agency revenue  =  incremental share
                +  activeness incentive
                +  rank-up bonus

settlement      =  agency revenue  ×  the partner's share  ×  FX
```

**Three incentives, not two.** This is the part the system originally got wrong.
Backstage's Revenue > Incentives page for September 2026 reads: rank-up $11.20K,
activeness $8.04K, incremental $23.21K, total $42.4K. The system knew about two
of them and was quietly under-reporting every partner.

---

## 3. THE THREE COMPONENTS

### 3.1 Incremental share

```
incremental = roster diamonds × $0.01 × TikTok's incremental rate
```

Applied to the partner's **own roster diamonds**, not allocated by some network
formula. That was confirmed by the reconciliation in section 5.

**Cards quote 5%.** TikTok's real rate moves with network volume, and the
instruction is that a card never promises a number a quiet month cannot pay.

| Month | Actual rate |
|---|---:|
| August 2026 | 4% |
| September 2026 | 8% |
| Board rate, what cards show | **5%** |

### 3.2 Activeness incentive

```
activeness = each creator's diamonds × $0.01 × that creator's activeness ratio
```

Summed across the roster. The ratio comes from the creator's **activeness level**
for the month.

| Level | Ratio | Status |
|---|---:|---|
| 0 | 0% | observed |
| 1 | 0.5% | **not confirmed**, never seen on a LEAP creator |
| 2 | 1% | confirmed |
| 3 | 2% | confirmed |
| 4 | 2.5% | confirmed |
| 5 | 3% | **not confirmed**, never seen on a LEAP creator |

**The level is not in the creator export.** It is carried in config per month,
refreshed by hand from Backstage: Revenue > Incentives > Contributions > By
creator. Where the current month has no entry the most recent month is carried
forward, and the card says so.

**A creator on no level earns the agency nothing from activeness**, however many
diamonds they make. therealmelty made 30,174 diamonds in September, 23% of that
roster, and produced $0 of activeness.

### 3.3 Rank-up bonus

```
rank-up = that creator's WHOLE month of diamonds
        × $0.01
        × the ratio of the tier they LEFT
```

Paid for each creator who moved **up a tier** this month. Note it pays on the
ratio of the tier they came **from**, and on their whole month, not just the
diamonds above the threshold.

---

## 4. THE SHARE LADDER

Set by the Agency Partner Programme Agreement, clause 5.

| Tier | Share |
|---|---:|
| Seedling | 80% |
| Growth | 85% |
| Performance | 90% |
| Elite | 95% |

The tier is a **monthly judgement LEAP makes** on creator growth, diamond growth,
compliance, retention, operational standards and overall contribution. It is not
computed, so it lives in config.

The card shows what every rung of the ladder would pay on exactly this month's
numbers, so a partner can see what moving up is worth.

> **Open question.** `config.json` has Stay Social on **Growth, 85%**. The live
> card reads **100%**, which is not a rung on this ladder. Either the deployed
> config has drifted from the repository, or a custom share was set outside it.
> This needs settling before anyone builds against the number.

---

## 5. THE RECONCILIATION, TO THE CENT

Backstage says Stay Social generated **$124.99** in September 2026. Worked from
our own data:

| Component | Working | Result |
|---|---|---:|
| Activeness | 7 of 7 creators match Backstage per-creator exactly. 71,173 × $0.01 × 2% = $14.2346 against its $14.23, and so on down the list | **$18.7934** |
| Rank-up | Nobody ranked up, every creator tier 1 to tier 1, and Backstage's activeness-only view agrees | **$0.00** |
| Incremental | $124.99 − $18.79 = $106.20, and 132,754 × $0.01 × 8% = $106.2032 | **$106.20** |
| **Total** | | **$124.9965** |

Against Backstage's **$124.99**.

That single reconciliation confirms three separate things at once: that
activeness is the missing third component, that the incremental rate applies to
the partner's **own** roster diamonds rather than being allocated by a network
formula, and that September's rate really was exactly 8.00%.

---

## 6. ROUNDING

**The breakdown is a column a partner adds up, so the parts must sum to the total
printed above them.**

Rounding each component independently and the total separately once produced
`incremental 33.04 + rank-up 0.00 = 33.03` on a card, which reads as a mistake
because it is one.

So: the agency figure is **the sum of the rounded parts**, never a separately
rounded sum.

---

## 7. PROJECTION

The card projects where the month lands.

- **Diamonds** are projected from last month's shape where the month is
  comparable, otherwise from the median day.
- **Activeness** is projected at the roster's own blended ratio, because it is a
  per-diamond rate like the incremental share.
- **Rank-ups are deliberately NOT projected.** A bonus that depends on crossing a
  threshold either happens or it does not. Modelling a fraction of one would put
  money on the card that nobody is owed.
- Under a week of readings, the card says the projection is young rather than
  printing a confident figure.

---

## 8. TRAPS

Every one of these has caused a wrong number at least once.

1. **The tier ratio and the activeness ratio are different numbers.** Conflating
   them silently pays rank-up money at an activeness rate. The code carries an
   explicit warning at this line.
2. **Three components, not two.** Omitting activeness under-reports every
   partner.
3. **Never put the actual incremental rate on a card.** Cards quote 5%.
4. **Sum the rounded parts.** Do not round the sum.
5. **Activeness levels are not in the export.** They are hand-carried per month.
   An absent level is not a zero level, and the card must say when it is carrying
   a level forward.
6. **Nothing is net of tax.** Every figure is before tax and the card says so.
   The code carries a `beforeTax` flag specifically to make a card that forgets
   impossible to write.
7. **A partner's creators are excluded from LEAP's coaching boards** because
   nobody at LEAP coaches them. That exclusion must never reach the revenue card,
   because the money is real.

---

## 9. CONSTANTS AND WHERE THEY LIVE

All in `creator-health/config.json`.

| Value | Path | Current |
|---|---|---:|
| Board rate | `revenue.incremental.boardRate` | 0.05 |
| Actual rates | `revenue.incremental.actualRate` | per month |
| FX | `revenue.usdToGbp` | 0.754074 |
| Share ladder | `partners.tiers` | 80 / 85 / 90 / 95% |
| Partner tier | `partners.agencies[].tier` | Stay Social: Growth |
| Activeness ratios | `revenue.activeness.ratios` | per level |
| Activeness levels | `partners.agencies[].levels` | per month, per creator |
| Projection cutoff | `partners.projectAfterDay` | 7 |

---

## 10. KNOWN ISSUE AT TIME OF WRITING

The Stay Social card for **29 November 2026** reports **0 creators, 0 earning,
0 diamonds, 0 valid LIVE days and 0 hours** for the whole month, against an
October that finished on **349,726 diamonds and £163.96**.

A partner roster does not go from 349,726 diamonds to zero for twenty-nine
consecutive days. This is far more likely to be an ingest or group-matching
failure than a real result, and it should be diagnosed before the card is trusted
or built against.

Things worth checking, in order: whether the daily export is landing at all;
whether the `Group` value in the export still reads exactly `Stay Social`; and
whether those creators have been reassigned or marked as left.
