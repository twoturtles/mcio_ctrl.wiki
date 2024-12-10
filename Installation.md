<style>
  /* CSS counter for h2 elements */
  h2 {
    counter-reset: h3counter;
  }
  h2:before {
    counter-increment: h2counter;
    content: counter(h2counter) ". ";
  }
  body {
    counter-reset: h2counter;
  }
</style>


# Installation Guide

This guide walks through the process of installing MCio and its dependencies.


## Installing Prism Launcher

The project currently uses Prism Launcher as the Minecraft launcher, with plans to develop a more lightweight solution that can be controlled via mcio_remote.

### MacOS Installation
```bash
# Download Prism Launcher
curl -L -O https://github.com/PrismLauncher/PrismLauncher/releases/download/9.1/PrismLauncher-macOS-9.1.zip

# Extract and clean up
unzip PrismLauncher-macOS-9.1.zip
rm -rf __MACOSX

# Create symbolic link for easy access
ln -s "Prism Launcher.app/Contents/MacOS/prismlauncher" .

# Create data directory and launch
mkdir prism_data
./prismlauncher -d prism_data

# Note: You can ignore the "Unable to Check for Updates" error
```

### Linux Installation
```bash
# Install Flatpak if not already installed
sudo apt install flatpak

# Add Flathub repository
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# Install Prism Launcher
flatpak install flathub org.prismlauncher.PrismLauncher

# Launch Prism Launcher
flatpak run org.prismlauncher.PrismLauncher
```

## MCio Mod Installation (2 Options)

The next step is to acquire the MCio mod. There are 3 options. You can either use a pre-configured instance, create your own instance using the pre-built MCio, or do an MCio build from source.

### Option 1 - Easy Installation 
I've already created a Prism Minecraft Instance with MCio installed. To install it:
```bash
# Quit the Prism GUI if running
./prismlauncher -d prism_data --import https://github.com/twoturtles/MCio/releases/download/MCioInstance/MCioInstance.zip
```

### Option 2 - Creating Your Own Instance

You can create your own Minecraft instance with Prism. If you've used mods while playing Minecraft, this process will be familiar.

1. Add Instance with these settings:
   - Name: MCio
   - Version: 1.21.3
   - Mod Loader: Fabric (Version 0.16.9)

2. Install required mods:
   - Right click the instance icon → Edit → Mods → Download Mods
     > Note: The Download Mods button appears in the upper right corner of the Mods window
     - Make sure Modrinth is selected in the top-left.
     - Fabric API will probably be the first choice, but you can search for it if necessary -> Select mod for download
     - Search for MCio -> Select mod for download
     > Note: If you have a different launcher, you can download the mod from its page on [Modrinth](https://modrinth.com/mod/mcio).
     - Review and confirm -> OK

### Option 3 - Manual Build
For those who prefer to build from source, see our [Build Instructions](Build-Instructions).


## mcio_remote Installation
- TODO
- mcio_remote: Available via PyPI (`pip install mcio_remote`)
- Or install from github

## Next Steps
After installation, proceed to the [Getting Started](Getting-Started) guide to learn how to use MCio.
