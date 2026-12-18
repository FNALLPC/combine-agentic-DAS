---
title: Setup
---

## Connecting to cmslpc

Open a terminal/console, connect to `cmslpc-el9` and prepare your working area.

```bash
ssh -L <YOUR USERNAME>@cmslpc-el9.fnal.gov>
```

## Folder Structure

Everything we will do for this exercise should live in `~/nobackup`. 

```
~/nobackup/cmsdas/
├── combine_agentic
├── ...
└── other_exercises
```

```bash
cd ~/nobackup/cmsdas

mkdir combine_agentic

cd combine_agentic
```

## Clone the github repo containing the inputs and config files

```bash
git clone https://github.com/FNALLPC/combine-agentic-DAS.git

#Note: Don't cd into this just yet. We have to do some other things first.
```

## Get Combine

The recommended way to use Combine is usually installed in a CMSSW environment. Because of technical issues between CMSSW and the agentic framework we'll use in this exercise, here we choose to pull a docker image with a pre-compiled Combine and run it with `apptainer`. 

On the LPC, your home directory is not big enough for the container. By default, apptainer will put its cache in your home directory, and you will get a “disk quota exceeded” message. To avoid this, we can tell apptainer to put its cache in your nobackup directory, which has much more space.

You should be in `~/nobackup/cmsdas/combine_agentic`.

```bash
export APPTAINER_CACHEDIR=$HOME/nobackup

apptainer pull docker://gitlab-registry.cern.ch/cms-cloud/combine-standalone

# This will create a file combine_standalone_latest.sif in the current working directory.
```

## Clone the AI toolkit and setup dependencies

```bash
git clone https://github.com/Emma-223/heptapod.git

cd heptapod
```

If you’re on LPC, the python version is 3.9, and we need 3.12. We can do the following to build a venv with python 3.12.

```bash
#get python 3.12, necessary on LPC
curl -LsSf https://astral.sh/uv/install.sh | env UV_UNMANAGED_INSTALL=$HOME/nobackup/uv/bin sh
export UV_PYTHON_INSTALL_DIR=$HOME/nobackup/uv/python
$HOME/nobackup/uv/bin/uv python install --no-bin 3.12

#make and activate a venv called heptapod_combine which uses python 3.12
$($HOME/nobackup/uv/bin/uv python find --system 3.12) -m venv $HOME/nobackup/venvs/heptapod_combine
source $HOME/nobackup/venvs/heptapod_combine/bin/activate
```

Now we need `toolbase`, the main dependency of HEPTAPOD. We're going to use a similar trick as we did when pulling the combine container to force things to install in `nobackup`.

```bash
#necessary on LPC
[ -e ~/.toolbase ] || { mkdir -p ~/nobackup/toolbase && ln -s ~/nobackup/toolbase ~/.toolbase; }
export PIP_CACHE_DIR=$HOME/nobackup/pip-cache

#necessary for any system
pip install toolbase
```

Install HEPTAPOD. Here I just install the combine bundle. Note that you should still be in the heptapod directory at this point.

```bash
tb install . --bundle combine
```

Note: this will print out some instructions on how to connect a harness. We don't have one yet. We install opencode in the next section, and we'll talk about connecting a harness in the actual content of the exercise.

## Setting up opencode

I use opencode ([https://opencode.ai/docs/](https://opencode.ai/docs/)) for this exercise, but if you prefer a different harness then you can use whatever you like.

You can install opencode with 

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

### Adding models to opencode

Fermilab provides access to a selection of open weight models. You can read the guidelines for that and obtain an API key here: [https://ai-coding.fnal.gov/models/](https://ai-coding.fnal.gov/models/).

For this exercise, I have provided an `opencode.json` file which is configured to make the open weight `qwen4-35b` model available. You need to copy it to `~/.config/opencode/opencode.json` and add your API key. (Note: you have to go get the API key yourself from the above link. I can't just put one in the github repo because the repo is public and API keys are not.)

```bash
cp ~/nobackup/cmsdas/combine-agentic/combine-agentic-DAS/opencode_config.json ~/.config/opencode/opencode.json
```

Open `~/.config/opencode/opencode.json` and replace `<API_KEY>` with your API key.

Run 
```bash
opencode
```
to open the CLI. Then run `/connect` and search for `LiteLLM`. When you are asked for an API key, use the same one you added to `~/.config/opencode/opencode.json`

Run `/models` to open the model selection window, and choose `qwen4-35b`.

Check that the model is connected by asking a simple question, even if it's a silly question. I usually use something like "Hi, am I connected and able to talk with you?". If you get any kind of a text response, then everything is working.

## Directory structure

After all of that, you should have:

```
nobackup/cmsdas/
├── combine_agentic/
│   ├── combine_agentic_das/
│   │   ├── datacards/
│   │   ├── opencode_config.json
│   │   ├── opencode.json
│   │   ├── initial_inputs.yaml
│   │   ├── general_instructions.md
│   │   └── README.md
│   ├── combine_standalone_latest.sif
│   └── heptapod/
│
└── ...
```
Where `heptapod` and `combine_agentic_DAS` are github repos.

## Setup on subsequent logins

Everything above only needs to be done once. When logging back in, you can just do

```bash
cd ~/nobackup/cmsdas/combine_agentic

source $HOME/nobackup/venvs/heptapod_combine/bin/activate
```