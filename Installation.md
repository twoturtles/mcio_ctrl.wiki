TL;DR - 
```
python3 -m venv mcio_venv
source mcio_venv/bin/activate
pip install mcio_remote
mcio demo
```

# Installation Guide

This guide walks through the process of installing MCio.

The recommended way to get everything running is to install the python package [mcio_remote](https://pypi.org/project/mcio_remote/), and then let it set up java, Minecraft and the mod. mcio_remote includes a Minecraft installer and launcher which makes installation and setup very easy.


## 1. Install mcio_remote

> Note: mcio_remote requires python 3.12 or greater.

Here are the recommended installation commands. These are tested on MacOS 14.6.1 and Ubuntu 24.04 LTS.

```
python3 -m venv mcio_venv
source mcio_venv/bin/activate
pip install mcio_remote
```

At this point you should have the ```mcio``` command in your path. This command provides a cli interface to several common operations. You can use the API to accomplish everything the mcio command does, but the command is useful for getting started.

## 2. Test the installation

Let's try it out!

```
mcio demo
```
This command does several things:
  * Installs Minecraft (directly from Mojang) in the default data directory (~/.mcio). This includes installing Mojang's java alongside the Minecraft instance.
  * Installs Fabric loader, fabric-api and the MCio mod (all from Modrinth) in the new Minecraft instance
  * Creates a new world and copies it into the Minecraft instance
  * Launches Minecraft directly into the new world
  * Launches a python GUI interface that you can use to control the player in Minecraft through the agent interface.

Once everything is running, you will have two seemingly identical Minecraft windows. One is the actual Minecraft window; the other is a python script that is receiving frames from Minecraft and capturing mouse and keyboard actions to send back to the Minecraft process. You can use either window and see the other follow along. The MCio gui is using the same interface that an agent would use.

## 3. Next step

Now that you've completed installation and tested it, go to [Getting Started](Getting-Started) for an overview of MCio.

## Addendum

Setting up Minecraft by hand is also relatively easy, especially if you're familiar with adding mods. I recommend [Prism Launcher](https://prismlauncher.org/); it works well on both Mac and Linux. You'll need to install Minecraft 1.21.3, the Fabric loader, and the fabric-api and MCio mods.

There's one other important step if you're using something other than mcio as a launcher - you must pass an environment variable to Minecraft to set the MCio mode. See [Getting-Started](Getting-Started) for an explanation of MCio mode. Under instance settings, Prism has a page for setting environment variables.

The choices are:
  * ```MCIO_MODE=async``` (default)
  * ```MCIO_MODE=sync```
  * ```MCIO_MODE=off```
