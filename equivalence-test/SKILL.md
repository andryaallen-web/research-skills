---
name: "equivalence-test"
description: "Plan, run, and write up an equivalence test (two one-sided tests, TOST) in R or Stata when a researcher needs to show two groups are close enough to call the same."
---

# Equivalence test

Use this when a result is "not significant" and the researcher needs to say more than that. Examples: a manipulation that should not differ across conditions, a null boundary effect in a manuscript, a reviewer asking for evidence of no effect, or a class analysis.

## Plan first, with the researcher's approval

1. Name the two groups, the outcome, and the question in one plain sentence.
2. Set the close-enough range before looking at the test. Prefer a reason tied to the scale or to theory (the smallest change that would change a decision). A benchmark such as half a standard deviation is the weakest reason (Lakens, Scheel, and Isager 2018). If it is used, say so in the limitations.
3. Prefer the range in raw scale units. A range in standard deviation units gives slightly biased results, and the TOSTER package warns about it.
4. Get a yes on the comparison and the range before running anything the researcher will build on.

## Run

In R with the TOSTER package:

```r
library(TOSTER)
res <- t_TOST(outcome ~ group, data = x, eqb = 0.5,
              eqbound_type = "raw", var.equal = FALSE, alpha = 0.05)
print(res)
```

- Welch version by default (var.equal = FALSE).
- Equivalence is supported when both one-sided tests are significant. This matches the 90% confidence interval falling inside the range.
- Run a rank-based check with wilcox_TOST when the outcome is a single ordinal item or the groups have different shapes.
- Run a sensitivity check with a smaller range and report where the conclusion changes.
- If more than one comparison was looked at, report all of them.
- In Stata, the tostt command from the tost package does the same test. Give both when asked.

## Report

Group sizes, means, and standard deviations. The traditional test. Both one-sided tests with t, df, and p. The difference with its 90% interval. The range and why it was chosen. The checks. Use the four outcomes: different, equivalent, both, or neither.

Limits to state: the test compares averages, so equal averages do not mean equal patterns. The conclusion depends on the range.

## Sources to cite

- Caldwell (2022), Exploring equivalence testing with the updated TOSTER R package, PsyArXiv, doi 10.31234/osf.io/ty8de
- Lakens (2017), Social Psychological and Personality Science, 8(4), 355-362
- Lakens, Scheel, and Isager (2018), Advances in Methods and Practices in Psychological Science, 1(2), 259-269
- The researcher's own R and package versions from citation() and packageVersion()

Comment the script so each step says where its code comes from. The write-up is the researcher's own. Leave tool and model names out of the script and the write-up.
