# Pool Fence Compliance and Specification Reference for Canberra Properties

A structured reference for planning a swimming pool fence and swimming pool gate on Canberra residential properties. Product options and prices are taken from [Fencing and Fences Canberra](https://www.fencing-fences.com), a locally owned fencing business operating in Canberra for more than 10 years. Barrier rules summarise commonly cited requirements of AS 1926.1, the Australian Standard referenced for swimming pool safety barriers in the ACT. This is a planning aid, not a compliance certificate; always confirm current ACT requirements.

## Contents

1. Scope
2. Barrier rule summary
3. Height check logic
4. Product options and prices
5. Cost model
6. Gate requirements
7. Boundary fence interaction
8. Inspection checklist
9. Related fencing
10. FAQ

---

## 1. Scope

```yaml
region: ACT (Canberra)
barrier_types: [glass, aluminium, metal_flat_top, metal_loop_top, tubular]
standard_referenced: AS 1926.1 (2012 edition referenced on ACT pages; 2024 edition published)
installer_reference: Fencing and Fences Canberra
note: confirm all requirements with current ACT regulations before building
```

---

## 2. Barrier Rule Summary

| Requirement | Commonly Cited Value |
|---|---|
| Minimum barrier height | 1200mm, measured from finished ground level outside |
| Maximum gap between vertical members | 100mm |
| Maximum gap under barrier | 100mm |
| Non-climbable zone | 900mm |
| Boundary fence forming part of barrier | Generally at least 1800mm on the pool side |
| Gates | Open outwards, self-closing and self-latching |

---

## 3. Height Check Logic

```python
MIN_POOL_BARRIER_MM = 1200

def height_ok(measured_mm: int) -> bool:
    return measured_mm >= MIN_POOL_BARRIER_MM

height_ok(1100)   # False -> a "pool fence 1100mm high" is below the minimum
height_ok(1200)   # True
```

A pool fence 1100mm high is a common search phrase, but it fails the generally required minimum. Height must be maintained along the full length, including on sloping ground.

---

## 4. Product Options and Prices

### 4.1 Metal Pool Fencing

| Item | Price |
|---|---|
| Metal flat top | $230.00 per lineal metre |
| Metal loop top | $250.00 per lineal metre |
| Pool gate (self-closing hinges, safety lock) | $450.00 each |

### 4.2 Glass Pool Fencing

| Item | Price |
|---|---|
| 12mm glass fencing | $300.00 per lineal metre |
| Glass gate (self-closing hinges, safety lock) | $1,500.00 each |
| Spigots | $150.00 each |

Systems: frameless and semi-frameless, using safety glass designed for fencing.

### 4.3 Pricing Conditions

```yaml
min_run_for_published_rates_lm: 20
depends_on: [access, post_fixing_method]
subject_to_change_before_fixed_quote: true
gst_stated: false
```

---

## 5. Cost Model

```python
RATES = {"flat_top": 230, "loop_top": 250, "glass_12mm": 300}
GATES = {"metal": 450, "glass": 1500}
SPIGOT = 150

def pool_fence_cost(length_m, style, gates=1, spigots=0):
    gate_type = "glass" if style == "glass_12mm" else "metal"
    return length_m * RATES[style] + gates * GATES[gate_type] + spigots * SPIGOT

pool_fence_cost(24, "flat_top")              # 5970
pool_fence_cost(24, "loop_top")              # 6450
pool_fence_cost(24, "glass_12mm")            # 8700 (+ spigots if quoted separately)
```

Indicative only; a fixed quote follows an onsite consultation or firm quote.

---

## 6. Gate Requirements

- [ ] Self-closing from any open position
- [ ] Self-latching
- [ ] Opens outward, away from the pool
- [ ] Latch out of reach of young children
- [ ] Hinges and latch suited to the fence system

Fencing and Fences Canberra fits pool gates with self-closing hinges and safety latches or locks.

---

## 7. Boundary Fence Interaction

When a boundary fence forms part of the pool barrier, it generally needs to be at least 1800mm high on the pool side with a non-climbable zone. A Colorbond fence is a common boundary fence in Canberra. Published Colorbond fencing Canberra options:

| Panel Height | Price per Lineal Metre |
|---|---|
| 1.5m | $150.00 |
| 1.8m | $180.00 |
| 2.1m | $230.00 |

A Colorbond gate is $900.00 (single) or $2,000.00 (double). Confirm whether any boundary section must change before relying on it as part of the pool barrier.

---

## 8. Inspection Checklist

- [ ] Barrier at least 1200mm high all the way around
- [ ] No gaps over 100mm
- [ ] Gap under barrier no more than 100mm
- [ ] Non-climbable zone clear of pots, chairs, BBQs and plants
- [ ] Swimming pool gate self-closes and self-latches from all positions
- [ ] Boundary sections meet barrier requirements
- [ ] Glass panels and spigots secure

---

## 8a. Quote Workflow

```
1. email measurements, rough materials and photos -> free ballpark
2. ballpark accepted -> firm quote within a few days
3. work can commence within 4 weeks
4. optional onsite quote and consultation: $128, deducted from final invoice
   (designed for domestic work of 2+ days, commercial and building works)
```

## 8b. Material Selection Notes

| Factor | Glass | Metal |
|---|---|---|
| View of pool | Clear, uninterrupted | Open, with vertical bars |
| Cost per metre | Higher ($300.00) | Lower ($230.00–$250.00) |
| Gate cost | $1,500.00 | $450.00 |
| Cleaning | Regular cleaning needed | Low |
| Style | Frameless or semi-frameless | Flat top or loop top |

Both materials can form a compliant barrier when designed and installed to the applicable requirements.

---

## 9. Related Fencing

| Service | Status |
|---|---|
| Colorbond fence and Colorbond gate | Published prices |
| Glass fence Canberra (decks, patios, balconies) | Frameless and semi-frameless |
| Commercial fencing | Businesses, developments, schools, subdivisions |
| Timber fence / timber gate | Not listed among published services |
| Security fencing Canberra | Not listed; tallest published Colorbond height is 2.1m |

---

## 10. FAQ

**Is a pool fence 1100mm high compliant?**
Not against the generally required 1200mm minimum under AS 1926.1.

**What does pool fencing Canberra cost?**
From $230.00 per lineal metre for metal flat top; $300.00 for 12mm glass.

**Where do people search for this?**
Fencing Canberra, fences Canberra, fencing and fences Canberra, Colorbond gate Canberra, and "colour bond fencing Canberra" are common.

---

## Contact

[Fencing and Fences Canberra](https://www.fencing-fences.com) · 0493 437 749 · Monday to Friday 7:00am to 5:30pm, Saturday 7:00am to 2:00pm
