---
title: "Connecting a harness with toolbase"
teaching: 10
exercises: 0
objectives:
- "Learn how to connect a local MCP server through toolbase"
---

This assumes you have followed the instructions in [setup.md](../setup.md).

If you are not already in `~/nobackup/cmsdas/combine_agentic/combine-agentic-DAS`, get there.

```bash
[username@cmslpc ~] cd ~/nobackup/cmsdas/combine_agentic/combine-agentic-DAS
```

## Configure `toolbase`

`toolbase` allows us to configure some things that are hard-coded in the tools. In other words, these are things that the agent does not get to choose itself.

```bash
[username@cmslpc combine-agentic-DAS] tb config set hetpapod base_directory $(pwd)

[username@cmslpc combine-agentic-DAS] tb config set heptapod combine_container /cvmfs/unpacked.cern.ch/gitlab-registry.cern.ch/cms-cloud/combine-standalone:latest #this tells the tools where combine lives

[username@cmslpc combine-agentic-DAS] tb config set heptapod combine_directory /code/HiggsAnalysis/CombinedLimit # the path to the combine code inside the container.
```

If any of these things change, e.g. you move to work in a new directory, you can run `tb config set` again to change them.

Check what you have set by running 

```bash
[username@cmslpc combine-agentic-DAS] tb config show heptapod
```

## Connect to opencode

Tell `toolbase` which tools we want to make available to the agent:

```
[username@cmslpc combine-agentic-DAS] tb activate heptapod/combine
```

Connect our harness

```bash
[username@cmslpc combine-agentic-DAS] tb connect opencode 
```

This will make a new `opencode.json` file (note that this is a different file than `~/.config/opencode/opencode.json` which we worked with in the setup instructions). The output of the above command will tell you where `toolbase` chose to put the new file. We're going to open it and make some edits. One of them (`protocol`) is to fix a technical bug, the other one (`--call-timeout`) allows our tool calls to run for up to half an hour before timing out. Open `opencode.json` in your preferred text editor and edit to make it look like the following, where `<username>` should be your username.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "toolbase": {
      "type": "local",
      "command": [
        "/uscms/home/<username>/nobackup/venvs/heptapod_combine/bin/toolbase",
        "serve",
        "--call-timeout",
        "1800"
      ],
      "protocol": "2026-07-28",
      "enabled": true
    }
  }
}
```

## Check that it works

Open the opencode CLI

```bash
opencode
```

Run `/mcps` to see a list of MCP servers. You should see one, called `toolbase`, and it should say "connected" next to it. Close the MCP window and ask the agent:

`load the heptapod__combine skill and tell me which tools are available to use for CMS Combine calculations`

The agent should respond with some basic information about Combine and a list of available tools.