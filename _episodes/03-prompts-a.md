---
title: "Running your first prompt"
teaching: 10
exercises: 0
objectives:
- "Run a couple of calculations"
---

## General instructions

If you're going to work on a project with several steps or run several versions of the same calculation, it can be helpful to provide the AI agent with a set of rules to follow. 

In `combine-agentic-DAS/general_instructions.md`, we give the agent a list of things that will apply for every calculation that we want to run, and some information about how we expect it to interact with us.

You don't need to tell the agent to read this, most LLMs will see that the file exists and read it as part of exploring their workspace on startup.

## Running

Get to `~/nobackup/cmsdas/combine_agentic/combine-agentic-DAS` and start opencode.

```bash
cd ~/nobackup/cmsdas/combine_agentic/combine-agentic-DAS

opencode
```

## Example prompt - simple asymptotic limits calculation

`Run blinded asymptotic limits for MLQ 500, 1000, 1500 and 2000, then print a summary of the results for me.` 

What you should see:

The agent will do some exploration of the current working directory and what files are available. Then it will proceed with completing the task.

If you haven't run anything yet, the first thing that should happen is the agent should call `InitializeInfoJSON` to convert your `initial_inputs.yaml` file into the json file that the rest of the tools will read from.

Next, you should see a tool call for `WriteCombineCommand`, followed by one `RunCombineCommand` for each MLQ, then a single `ReadLimitOutput`.

The agent should end by printing you a summary of the results it read.

This is an example of a tool call to `WriteCombineCommand`:

![Example WriteCombineCommand](../fig/tool-call-asym.png)

It writes the Combine commands for all four datacards in a single call. They will all have the options `-M AsymptoticLimits` and `--run blind`. They will also all have `--setParameters` and `--freezeParameters`, but the tool will pull the value of `scale_factor` from `info.json` for each mass.

Open up `info.json` and take a look. In addition to the information from `initial_inputs.yaml` that we started with, you should see information from the calculation we just ran. 

This is the main purpose of the `info.json` file. All of the tools read from and/or write to this file, so it is a log of exactly what was done.

Note: The signal scale factor is a technical trick. Combine is most stable running calculations near `r=1`, so we can scale our signal yield such that we set limits in this region. This is fine, as long as we account for the scale factor when converting from limits on `r` to limits on physical quantities such as cross section. See "Bonus Exercise 2" in [Bonus Exercises](./06-bonus-exercises.md)

## Example prompt - limits with toys

`Calculate limits with toys, for the same masses. Use 500 toys in your calculation and set the minimum r to 0.8. Limit the maximum r to 1.2 for 500 and 1000, and 1.4 for 1500 and 2000. Do this for the median expected (quantile=0.5) limit.` 

What you should see:

The agent should call `AddToInfoJSONFile` to add a new key pointing to our maximum `r` , with the specified value for each mass. Same for the minimum `r`.

This time, the tool call to `WriteCombineCommand` should look like this:

![Example WriteCombineCommand for limits with toys](../fig/tool-call-toys.png)

This incorporates things we wrote in the prompt and things we specified in `general_instructions.md`. Since the values of `rMin` and `rMax` can vary by mass, the tool gets them from `info.json` in the same way as the scale factor.

## Example prompt - have the agent compare results

`Print a summary table comparing the median expected limits from the asymptotic limit calculation with those from the limits with toys calculation.`

There are no tools for this one, we're just asking the agent to organize what it already calculated. Organizing information and pointing out patterns are things that AI agents do well. (Side note: depending on which LLM you use, you may get this summary automatically in the output of the previous prompt.)

**Very important comment about this example:** 

- You should *always* double check any claims made by an LLM. Many of them do have some basic math/statistics/physics information in their training data, but it may be incomplete. This means that LLM generated text may not cover all of the subtleties of real world results. My advice is to use the LLM's answer as a starting point, but make sure you fully validate everything before you share it with other people. For an example of an agent giving incorrect output, see "Bonus exercise 3" in [Bonus Exercises](./06-bonus-exercises.md)

With that in mind, think about the answers to the following questions:

How close are the results of the two calculations?

Is the answer different for different LQ masses?

## What's next?

In the next section, we'll run some more limits with toys calculations.