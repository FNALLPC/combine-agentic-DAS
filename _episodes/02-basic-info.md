---
title: "An overview of the framework and inputs"
teaching: 10
exercises: 0
objectives:
- "Read about the framework and the input data"
---

## AI philosophy behind the framework

Physics decisions should be made by human scientists. AI agents can assist in implementing your decisions. 

- You don't have to understand all of the technical inner workings of Combine
- You do have to know what calculation you want to run and have an idea of the underlying statistics concepts.
- Remember: your analysis will at some point have to pass a statistics committee review, and you will have to document exactly what you did with Combine to run your statistical analysis.

-> This framework provides an organizational structure around Combine. It does not equip an agent to make decisions about what is best for your analysis.

## A little info about HEPTAPOD

The HEP Toolkit for Agentic Planning, Orchestration and Deployment (HEPTAPOD, [https://arxiv.org/abs/2512.15867](https://arxiv.org/abs/2512.15867)) is a framework that gives AI agents tools to use common HEP software. It was initially developed for theorists. Now, it is being expanded to include some experimental HEP software.

In this exercise, we give a demo of the newly-added `combine` bundle of HEPTAPOD, which allows an AI agent to run a limit calculation with CMS Combine. Over the course of the coming few months, we expect to add support for other functions of Combine.

The `combine` bundle is focused more on automation than on decision-making, and it is intended to be usable on any system where you can use Combine, with or without web access. You provide a description of the calculation you'd like to run, then an agent plans and executes it, keeping logs of exactly which commands are run and where the outputs are stored. The agent has access to the output of `combine --help` and a short skill file to help it choose the correct command line options for Combine based on your input. It does not have access to the full Combine documentation, or to any authentication-protected sites like the CAT group's CMS Talk forum.

This work is part of the University of Alabama CMS Group's Genesis Phase 1 grant. This is a private project being done by the University of Alabama CMS group, independent of the CMS Common Analysis Tools group. Any results you produce with this framework need to be fully validated in the same way as we validate results which had no AI use.


## How does it work?

The framework assumes you have already created your datacards. These are just text files containing your analysis results. You can read about datacard preparation here [https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/latest/part2/settinguptheanalysis/](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/latest/part2/settinguptheanalysis/), but you won't have to do it now. The datacards you need for this exercise are provided in the `combine-agentic-DAS` repo.

The user provides a file `initial_inputs.yaml`  with some basic information: A label for each datacard (e.g. `M_300`), the signal mass hypothesis for this datacard, and the path to the datacard. It can contain any additional information you want to make known to the agent. This is provided for you in the `combine-agentic-DAS` github repo, but you will need to edit it to have the correct filepaths for the datacards. 

Open `initial_inputs.yaml` and replace <username> with your username everywhere that it appears. Note that you could do this by hand, or you could ask the agent.

The agent converts `initial_inputs.yaml` to a file `info.json` . This file serves as your log for what has been done and where the outputs are stored. Every tool in the bundle reads from and/or writes to `info.json` , and it is the tools which edit the file, not the LLM, so it is safe from hallucinations. 

The most important tool is `WriteCombineCommand`. The agent chooses which command line options are appropriate for the task, and specifies the location of any relevant information in `info.json`. Then the tool pulls the required information from `info.json` and puts it into a template Combine command. The complete command is written to `info.json`. 

The next most important is `RunCombineCommand`, which pulls a command from `info.json`, runs it, captures the stderr and stdout, and writes the output root file path to `info.json`.  The stderr and stdout are written as txt files in the same directory as the output root file. In this case, the agent specifies where the command is located in `info.json` and where the output should be stored.

The rest of the tools are just utilities to add information to `info.json`. That's why I called this an "organizational framework". The bulk of what we expect the agent to do is manage the `info.json` file and keep track of where everything is stored. The tools exist to standardize how that is done and to force accurate logging. The actual physics is contained in your prompt and in Combine.

## Input data

In this exercise, we are going to run some examples of limit calculations. We are going to look at data from EXO-24-019 ([https://arxiv.org/abs/2612.17320](https://arxiv.org/abs/2612.17320)) as an example. This analysis searched for pair-produced leptoquarks in the electron+quark decay channel. Here's what the limit results looked like:

![The EXO-24-019 limit plot](../fig/LQ1-limit-plot.png)

This plot contains a lot of information.

### x-axis:

The mass of the signal particle

### y-axis:

cross section times branching fraction squared ($\beta^2$):  $\beta$ is the branching fraction for decay to $eq$ (as opposed to $\nu_e q$). The experimental upper limits are set on $\sigma\beta^2$ because the analysis only considers decay to $eq$ (so we have to include $\beta$) and the signal particle is produced in pairs (so $\beta$ is squared).

### Experimental limits:

- Observed (black squares): The upper limit on the signal cross section at each mass, based on what we observe in data.
- Expected (black dashed): The upper limit on the signal cross section we expect to set for each mass if leptoquarks do not exist.
- 68% and 95% expected: The uncertainty bands on the expected limit
- General note: If the observed limit is above the expected limit, then we observed more data than the predicted SM background. If the observed limit is below the expected limit, we observed less data than the predicted SM background.

### Theory cross sections

Signal cross section (blue, red, purple) vs mass of three different theory models for the signal process considered in the search. For each, we set a lower limit on the signal particle mass by looking for the intersection of the theory curve with the experimental limits.

## Limit setting - crash course

1. Choose a test statistic. See the ones available in Combine here: [https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/latest/part3/commonstatsmethods/#computing-limits-with-toys](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/latest/part3/commonstatsmethods/#computing-limits-with-toys)
2. Determine the distribution of the test statistic in two different cases: The background-only hypothesis (signal does not exist) and the signal+background hypothesis (signal does exist). We'll talk more in a minute about how you actually get the test statistic distribution.
3. Extract the limit by comparing the test statistic calculated from data with the b-only and s+b distributions. I'm not going to go through this in detail here, but for more information you can see the sources listed below.

Note: In Combine, limits are set on a dimensionless quantity called signal strength. In most of the literature this is given the symbol $\mu$, but inside Combine it's the symbol `r`. Once we have set limits on `r`, then we can convert those into limits on whatever physical quantity we are interested in, such as cross section. See "Bonus Exercise 1" in [Bonus Exercises](./06-bonus-exercises.md).

Refs:

*Presentation of search results: the CLs technique.* Alex Read, 2002. https://iopscience.iop.org/article/10.1088/0954-3899/28/10/313

*Higgs statistics for pedestrians.* Eliam Gross and Amit Klier, 2002. https://arxiv.org/abs/hep-ex/0211058

*The CMS statistical analysis and combination tool: Combine.* The CMS Collaboration, 2024. https://arxiv.org/pdf/2404.06614

## What calculation are we running?

We're going to pretend that you're starting a new limit calculation using the datacards from EXO-24-019.

Suppose you read through the Combine documentation page linked in step 1 from the above, and found that there are two methods of setting limits:

- `AsymptoticLimits`, which relies on an approximate distribution of the LHC-style test statistic, using the information from the datacard as input (more about the approximation in question: [https://arxiv.org/abs/1007.1727](https://arxiv.org/abs/1007.1727). It boils down to the assumption that your test statistic distributions are approximately $\chi^2$ distributions).
- `HybridNew`, which throws toys based on the event yields and uncertainties described in your datacard, then uses them to build test statistic distributions.

You notice that `AsymptoticLimits` relies on an approximation, while `HybridNew` can be resource intensive if you run with many toys. You'd like to try both methods with a few of your datacards and examine the results. 

In this exercise, we will interactively run a few versions of a limit calculation for a few of the EXO-24-019 datacards. We'll use masses 500, 1000, 1500, and 2000 GeV to make sure we get a sense of how the calculation changes with increasing LQ mass.