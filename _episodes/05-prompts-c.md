---
title: "Test statistic distributions"
teaching: 10
exercises: 0
objectives:
- "Plot the test statistic distributions"
---

You can plot the test statistic distributions calculated in the `HybridNew` method, and we have included a tool in HEPTAPOD that allows an agent to do this. The tool runs Combine's `plotTestStatCLs.py` script, which takes the output file from our limits with toys calculations as input and produces a file `test_stat_distributions.root` as output. We can ask the agent to write a script to save all the plots as png files, to make them easier for us to look at.

`Obtain the test statistic distributions from the limits with toys calculations, then write a simple script to save them as png files.` 

For an explanation of these plots, see [https://cms-talk.web.cern.ch/t/questions-on-hybridnew-results/29979/9](https://cms-talk.web.cern.ch/t/questions-on-hybridnew-results/29979/9). This same thread also answers the question in the previous section about narrow uncertainty bands. 

- Side note: If you have time, scroll up to the top of the thread and read the whole thing. This is an excellent example of what it looks like to ask a question of the Combine experts and work through the answer. This was not our analysis, but it had a lot of similarities to ours, so we used this thread as a reference while calculating our own limits. 

Remember that the `AsymptoticLimits` method assumed the test statistic distribution was a $\chi^2$. One thing you should notice about our actual test statistic distributions is that the ones for MLQ 1500 and 2000 are discrete bumps. You may not remember off the top of your head what a $\chi^2$ distribution looks like, but you should know that it's continuous. Based on that, do you think it's a good idea to use the `AsymptoticLimits` method for high MLQ? Why or why not?

Do you think we have enough toys in our `HybridNew` calculation, or should we add more? Our limit is calculated by integrating over these histograms, so the question is really "do you think this histogram is well populated?".

## Story time 

I worked on EXO-24-019 as a graduate student (before AI use was widespread), and it was the main topic of my dissertation. I took over the limit calculation from a senior research scientist while we were still figuring out how we wanted to do it. The first thing I was asked was to double check everything about the lower uncertainty bands at high LQ mass, because most people will look at those numbers and say they look wrong. Intuitively, we expect uncertainties to be symmetric about the central value. However, in this case, we are very close to a physical boundary (i.e. we can't observe less than 0 events), so we don't necessarily expect symmetric uncertainties. 

Comparing our test statistic distributions with the ones in the above-linked CMS talk thread was how we convinced ourselves and everyone else that our narrow lower uncertainty bands are correct given the low statistics at high LQ mass. I had to answer "why are your lower uncertainty bands so narrow?" in *every single presentation* I gave about the analysis. It happened so often that I had a pre-made slide I would copy into every presentation (including my defense) showing a test statistic plot and linking to the CMS talk thread with Kyle's explanation of limits in the low statistics regime. My point in sharing this story is: 

- The way that we validate our results and justify them to other scientists hasn't changed much with the introduction of AI tools. Even if you produced everything for EXO-24-019 with this AI toolkit, you would still have to find a source to explain the narrow lower uncertainty bands, and explain why that is correct in the low statistics regime.

Our exercise ends here, because this is the point where human scientists make a physics decision. If I was actually doing this analysis in real life, I would write all this up into slides and show it to some other folks in my group.

## Thank you!

Thank you for checking out my DAS exercise! Please let me know how it went. I've developed all of this in just the last few months, and I'd like to hear what other people think of it :)

If you want to see more of HEPTAPOD, check out the Generators short exercise led by Steve Mrenna.

If you have any questions/comments about the HEPTAPOD Combine toolkit, or you just want to talk with someone who successfully made it through a PhD on a CMS analysis, you can reach me at:

Em Pearson (they/them)

email: eipearson@ua.edu

mattermost: @eipearso (note: CERN will tell you my name is Emma. That is my given name, but I go by Em)