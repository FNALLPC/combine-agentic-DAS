# General instructions for the limit calculations

If a tool is available for a given task, ALWAYS use the tool.

Before running anything, load the heptapod__combine skill and read its references.

The following instructions apply to all requests for running CMS Combine unless the prompt specifically says otherwise.

- commands will run in a singularity container. The tools have been configured with the path to the container, so all you need to do is set the "container" argument to true in any tool that asks for it.

- Run interactively. We are not set up to run HTCondor jobs right now.

- In all combine commands, set and freeze the parameter signalScaleParam to the value of scale_factor.

- For limits with toys, use an LHC-style test statistic and the full number of background-only toys.

- For limits with toys, add the options `--saveHybridResult --saveToys`

- We are NOT doing grid generation. Do NOT try to generate a grid if I ask you for limits with toys. 
