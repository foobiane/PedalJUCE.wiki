## Introduction

PedalJUCE currently does not yet have freely-available binaries as it's still under active development. Thus, users are encouraged to compile and build PedalJUCE on their own system. This guide discusses how to build PedalJUCE.

## Instructions

1. Install JUCE on your system by downloading it [here](https://juce.com/download/).
2. Clone this repo.
3. In the repo, there is a file named PedalJUCE.jucer. Open this up using the Projucer binary included in your JUCE installation.
4. Once opened, a GUI window should appear. Towards the bottom left, there should be a small plus icon. Click on it to create a new export target that corresponds to your particular system.
5. At the top of the screen, click the drop down menu and select your system's exporter. An icon to the right of the drop box should then appear.

From here, the instructions are system-dependent. macOS users will need to have XCode installed to build PedalJUCE, and Windows users will need to have Visual Studio 2022. In either case, there should be a build menu for the user towards the top of the screen; select the option to build and PedalJUCE will automatically build all targets.

PedalJUCE builds into both a VST and a standalone app, so use whatever's most relevant for you.