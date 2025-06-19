## Introduction

When creating PedalJUCE, one of my primary motivations was to abstract away much of JUCE's boilerplate, similar to the way [externals are created in Pure Data by Miller Puckette](https://github.com/pure-data/externals-howto). This design decision was made to allow better access to effect creation and manipulation, allowing for faster prototyping. The way we achieve this paradigm in PedalJUCE is outlined below.

## The Pedal class

All pedals in PedalJUCE are intended to be derived from the Pedal class (found in Source/Pedal.h). It provides a base pedal implementation that extends `juce::Component` (providing the visual layer) and `juce::AudioProcessor` (providing the audio manipulation layer). Many of the pure virtual methods from `juce::AudioProcessor` are overridden and left unused, since they don't really add anything. This trims away a lot of useless boilerplate. Pedal.h also handles all of the logic needed for connecting pedals.

## Necessary boilerplate

While we were able to trim away a lot of that useless boilerplate in Pedal.h, there is still some stuff we need to do for every pedal implementation. In addition, you will need to have a solid understanding of JUCE to implement things properly (the documentation is pretty good, though, so don't be afraid to do some reading). 

The following steps are necessary for custom pedals to work properly in PedalJUCE:

- Pedal implementations are declared *and* defined in their own header file (.h extension).
- All custom pedals should be put in Pedals/Custom. You can house the .h file and any resources in a subdirectory if you would like.
- Each implementation must contain a class that publicly extends Pedal *and* matches the name of the file itself.
- You must fully reimplement the following methods in your pedal class:
  - `virtual void processBlock(juce::AudioBuffer<float> &buffer, juce::MidiBuffer &midiMessages) override;`
    - This method takes a block of samples (and/or MIDI messages) and modifies them. This is where you create the effect.
  - `virtual void paint(juce::Graphics& g) override;`
    - This is where you draw your pedal to the screen.
- You are *encouraged* to reimplement the following methods and fields:
  - `virtual void prepareToPlay(double sampleRate, int maximumExpectedSamplesPerBlock) override;`
    - This method saves the sample rate and block size for use in your DSP function. It also is a good place to do any necessary preprocessing.
  - `virtual bool acceptsMidi() const override;`
    - Override this if your pedal accepts MIDI. It is set to false by default.
  - `virtual bool producesMidi() const override;`
    - Override this if your pedal produces MIDI. It is set to false by default.
  - `int numOutputChannels;`
    - If your effect has multiple output channels, redefine this as a private member. By default it is set to 1.
  - `int numInputChannels;`
    - If your effect has multiple input channels, redefine this as a private member. By default it is set to 1.

## Useful things in the Pedal class

WIP

## Getting custom pedals into PedalJUCE

*For a simpler explanation, please use [this guide](https://github.com/foobiane/PedalJUCE/wiki/Building-PedalJUCE) to build PedalJUCE after adding a new pedal.*

To get our pedals into PedalJUCE, we use a script. This script (located at Pedals/IncludeScript/IncludeAll.c) runs before compilation, scanning all pedal files in Pedals/ and including them in a handy header file created at Source/PedalIncludes.h. This script also generates some useful constants in our code, including a vector of all imported pedal names labeled `PEDAL_TYPES` and a method for creating a pedal from a name labeled `getPedalFromName`. **You probably won't need these, but it's good to know for what's to follow.**

For Mac users, this script should compile and run automatically before PedalJUCE compilation. Currently, Windows and Linux users must compile and run the script themselves before compiling PedalJUCE. You can use your system's included compiler (GCC for Linux, MSVC/clang for Windows) to do this.

In all cases, you must completely recompile PedalJUCE. This is annoying, but currently, a framework for reading pedal data at runtime has not been devised. Luckily, Projucer makes this very easy, and it will handle all the annoying compilation stuff for you. In PedalJUCE.jucer, set your Exporter to your system's (i.e., XCode for Mac, Linux Makefile for Linux, and Visual Studio for Windows) and compile from there. 

Because we used the script to generate our include file before recompilation, PedalJUCE should now detect any custom pedals you gave it using the constants we defined before. You can then see and add your pedal to the editor via the add pedal button towards the bottom of the screen.

## An example: BuiltIn/GainStage/GainStage.h

WIP