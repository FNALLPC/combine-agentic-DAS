---
title: "Running more limits"
teaching: 10
exercises: 0
objectives:
- "Run limits with more toys"
---

This assumes you are continuing the same opencode session from the previous section.

## Using more toys

Example prompt:

`Run another limits with toys calculation. Use the same settings, but this time use 1000 toys.` 

Note: This will take a while to run. This is why, in the setup instructions, we specified a half-hour timeout.

How do these results compare to the `HybridNew` results we ran earlier with 500 toys? And how do they compare to the `AsymptoticLimits`?

- Hint: If you don't remember what our earlier results were, you could ask the agent for another summary table.

## Uncertainty bands

So far, our results are all coming out pretty close to each other, so you might think it doesn't matter what method we use. However, we've only checked the median expected limits. What about the uncertainty bands?

`Repeat the previous limits with toys calculation for the -1 sigma uncertainty band (0.16 quantile). Use the results of the AsymptoticLimits calculation to estimate a reasonable range for r.` 

Same question as before: how do these results compare with the `AsymptoticLimits` method? Does the answer to this question vary with LQ mass? 

Why do you think that is? (Relevant information: The event yields for each LQ mass are given in the paper here https://arxiv.org/abs/2612.17320) 

- Hint: If we have a very small expected background yield, there is not much space for our observation in data to fluctuate downwards, because we can never observe fewer than 0 events. Think about how that would affect the uncertainty bands on the expected limit. If you get stuck, move on to the next part, because it answers the question.