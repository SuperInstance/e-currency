# e-currency

E-values as decision currency: anytime-valid bidding for scarce slots.

Agents bidding for a scarce resource with p-values can peek continuously
and false-allocate far above the nominal level. Bidding with an e-process
(a nonnegative supermartingale under the null) keeps false allocation at
or below `alpha` no matter when anyone looks (Ville's inequality).

## Measured (Oracle aarch64, 2026-12-27, seeded)

2,000 null agents, 500 peeks each, alpha = 0.05:

| currency | false-allocation rate |
|---|---|
| peeked p-value | 0.407 |
| e-value (this crate) | 0.046 |

Update cost: 12.1 ns/op on one Ampere core. Whole decision loop fits in
~2.5 MiB RSS. CPU-only, always-on friendly.

## Use

```rust
use e_currency::{allocate, Bidder};
let mut a = Bidder::new(0.5, 0.05);
for _ in 0..50 { a.observe(1.0).unwrap(); }
assert_eq!(allocate(&[a]), Some(0)); // None = nobody earned the slot yet
```

Refusing to allocate is a valid, counted outcome — `allocate` returns
`None` until some bidder's e-value crosses `1/alpha`.

## When NOT to use

- Observations unbounded or heavy-tailed without a bounded transform:
  the betting factor needs `[0, 1]` data (clip/transform first, and say so).
- You need power-optimal tests: fixed betting fraction is conservative;
  see `e-process` for aGRAPA/plug-in strategies and confidence sequences.
- One-shot decisions with no peeking: a plain p-value is fine and simpler.

## Near misses — where to look next

- Close but need confidence sequences / betting strategies: `e-process`.
- Close but many hypotheses at once: `seqe-guard`.
- Close but allocating a divisible budget, not a slot: `escrow-budget`,
  `linear-budget`, `constraint-governor`.
- Close but deciding *when* to check: `agent-perception`, `deadband-primitive`.

## Goes with

`constraint-governor` (slot winner feeds the governor), `e-process`
(monitoring), `proof-carrying-decision` (certificate for the outcome).

## Help improve / expand

Open invitations, sized for a minimal agent: (1) aGRAPA adaptive lambda
with the same seeded false-allocation test; (2) multi-slot auction where
e-values compose by product/mean with validity conditions stated;
(3) weighted alpha spending across agent classes. Keep the seeded
null test green — it is the contract.

MIT. Zero dependencies. `#![forbid(unsafe_code)]`.
