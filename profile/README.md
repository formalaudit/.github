# FormalAudit

`theorem bound (n : Nat) (h : n ≤ n + 1) : n ≤ n + 1 := h`

Zero axioms. The caller supplied the bound.

[**SpecCone**](https://github.com/formalaudit/speccone) traces Lean 4 proof assumptions across revisions. Run `python3 -m speccone demo` from the checkout.

[**PaperSpecDrift-Bench**](https://github.com/formalaudit/paperspecdrift-bench) pairs identical Lean code with different claims in a controlled suite of 160 projects.

Maintained by [@zxcipo753](https://github.com/zxcipo753).
