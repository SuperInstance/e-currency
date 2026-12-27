# CONTRACT — e-currency
Role: anytime-valid slot bidding. In: observations in [0,1]. Out: win/no-win + allocation index.
Signatures: `Bidder::new(null_mean, alpha)`, `observe(x) -> Result<f64, Refusal>`, `wins() -> bool`, `allocate(&[Bidder]) -> Option<usize>`, `max_constraint_error() -> f64`.
Refusals: `OutOfRange`, `BadParameters` — named, never panics.
Invariants: false-allocation <= alpha under arbitrary peeking; state unchanged on refusal.
Not: unbounded data, power-optimal testing (see e-process).
