---
title: "A couple bonus exercises"
teaching: 10
exercises: 0
objectives:
- "Convert limit on r to limit on cross section"
- "Understand how the signal scale factor was caclulated"
- "See an example of an agent giving incorrect output"
---

## Bonus exercise 1: Converting from `r` limits to cross section limits

The formula is 

$$
\sigma_{limit} = r_{limit}\times \sigma_{theory}\times scale\_factor
$$

Tell the agent the above formula, and ask the agent to write a short script converting the `r` limits from each of the previous examples to cross section limits. The units will be $pb$. Note that the theory cross sections were provided in `initial_inputs.yaml`, so they should have shown up in `info.json`.

How does the expected cross section limit compare to the theory cross section? 

(Hint: the median expected limits on the cross section are the limits we would set if leptoquarks don’t exist. We calculate them as a way of measuring our experimental sensitivity to leptoquark signal. If the theory cross section is less than the expected cross section limit at some mass, that means we don’t have the experimental sensitivity to see a leptoquark of that mass, even if it did exist. In other words, $\sigma_{theory}<\sigma_{limit}$ implies that we have too much background and/or the predicted signal is too small for us to have a chance of seeing it.)

## Bonus exercise 2: more about the scale factor

If you have time and are curious, you can try running some of these commands without the scale factor. They will be unstable, and you may have to fiddle with the settings to get them to run at all. (I would start by lowering `rMax` at low MLQ and raising it at high MLQ). 

If you can get them to run, you should see that the un-scaled `r` limit is of the same order of magnitude as the scale factor. This is actually how we calculated the scale factor in the first place.

$$
\sigma_{limit} = r_{unscaled}\times\sigma_{theory} = r_{scaled}\times\sigma_{theory}\times scale\_factor
$$

Since we want $r_{scaled}\sim 1$, we need $\frac{r_{unscaled}}{scale\_factor} \sim 1$, or $r_{unscaled} \sim scale\_factor$

## Bonus exercise 3: an example of a bad run

This was a failed run at the first limits with toys prompt. The agent fails to find the `--expectedFromGrid` option when setting up the command to run the median expected limit. It then decides to run asymptotic limits and justifies that decision by telling me something that is blatantly untrue.

![An example of an agent giving incorrect output](../fig/bad-output.png)

What's not true?

- "The Asymptotic method is the standard way to obtain expected limits, whereas the Hybrid method ... is typically used for calculating observed limits" -> This is not true at all. Both methods can calculate expected and observed limits, and the difference between the two methods is how we obtain the test statistic distribution (i.e. do we approximate it as a $\chi^2$ or throw toys?).