# Development setup

- Get an IDE setup: Visual Studio for Windows, or Xcode for macOS
  - For Visual Studio, make sure you download the relevant add-ons for C++ development
- Clone this repo
- Follow this [JUCE tutorial](https://docs.juce.com/master/tutorial_create_projucer_basic_plugin.html) on getting started with JUCE for audio plugins
  - Any steps where it says to create a project with Projucer, just ignore and open the already-created `osci-render.jucer` file
  - Make sure you setup the optional plug-in debugging

# What is an audio plug-in / DAW?

- Digital Audio Workstation (DAW) is just audio software that can host a plug-in https://en.wikipedia.org/wiki/Digital_audio_workstation
- This video is surprisingly good for explaining audio plug-ins https://www.youtube.com/watch?v=awxotny66w8

# Getting to grips with JUCE

- These tutorials are AMAZING for learning JUCE https://juce.com/learn/tutorials/
- JUCE has classes for (almost) everything you could need, just search "juce blah" and you will very likely find the class reference or a forum post
- To create new files in the project, first create a file outside of the IDE (e.g. just copy an existing .cpp and .h file) and then add them to the same place within Projucer
  - Look at this tutorial for more details! https://docs.juce.com/master/tutorial_manage_projucer_project.html
  - If you want to add non-code files, e.g. images, binary files etc. then just do the same as above, but put them in the `Resources` folder
    - To access them in code, the raw data is accessible via `BinaryData::filename_ext`, e.g. [here](https://github.com/jameshball/osci-render-juce/blob/069633a086bf5ac07b94c50b58ef227a9780ef85/Source/MainComponent.cpp#L66)
  - Whenever you make a change, make sure to save the projucer project and it should update the IDE solution file

# Getting to grips with the code base

- The two most important classes are `OscirenderAudioProcessor` which is in [PluginProcessor.cpp/h](https://github.com/jameshball/osci-render-juce/blob/master/Source/PluginProcessor.cpp) and `OscirenderAudioProcessorEditor` in [PluginEditor.cpp/h](https://github.com/jameshball/osci-render-juce/blob/master/Source/PluginEditor.cpp)
  - These are the main classes for everything audio-related and GUI-related respectively
- The AudioProcessor can function completely independently of the AudioProcessorEditor (GUI)
  - The DAW interacts with the AudioProcessor directly using parameters which you register at the start of the program using addParameter, e.g. [here](https://github.com/jameshball/osci-render-juce/blob/069633a086bf5ac07b94c50b58ef227a9780ef85/Source/PluginProcessor.cpp#L125)
    - I've defined several custom parameters that are basically just wrappers around several atomic data types, e.g. in [here](https://github.com/jameshball/osci-render-juce/blob/master/Source/audio/EffectParameter.h) and [here](https://github.com/jameshball/osci-render-juce/blob/master/Source/audio/BooleanParameter.h) (there are JUCE versions of this already but they are non-atomic)
- Everything related to the colours/design of osci-render is controlled [here](https://github.com/jameshball/osci-render-juce/blob/069633a086bf5ac07b94c50b58ef227a9780ef85/Source/LookAndFeel.cpp)
  - Look at [LookAndFeel_V4](https://docs.juce.com/master/classLookAndFeel__V4.html) for a reference for the functions that can be overwritten to change the style of components
- All the code has been written for osci-render explicitly, except stuff in `Source/chinese_postman`, `Source/ixwebsocket`, and all the C files in `Source/lua`

# Multi-threading

- There are two main threads involved in a JUCE audio plugin
- Audio thread
  - This is responsible for filling the audio buffer. At its simplest, it could just be filling an audio buffer with a sine wave
  - You can think of this thread as running this https://github.com/jameshball/osci-render-juce/blob/069633a086bf5ac07b94c50b58ef227a9780ef85/Source/PluginProcessor.cpp#L453 and only this
  - This thread must NOT STALL at all costs because you will notice the audio cutting out
- Message thread
  - This is where all GUI stuff happens
  - Whenever you are painting, resizing, clicking a button, etc. etc. all the callbacks will be running on the message thread
  - It doesn't matter (in general) if this thread is slow because it doesn't (in general) stall the audio thread
- Unsurprisingly, there is constant communication between the audio and message threads so we need to guarantee safe memory access (i.e. no C++ data races)
  - Atomics are used for as much as possible in osci-render, e.g. all data related to effects like their value/max/min are all atomic so they are safe to modify/access.
  - Where larger critical sections are required (e.g. iterating over a vector shared by multiple threads), there are multiple types of locks used in osci-render
    - If the critical section is very short, then [SpinLocks](https://docs.juce.com/master/classSpinLock.html) are probably the best option as they are are 100% user space
    - If the critical section is long for one or more threads, then [CriticalSections](https://docs.juce.com/master/classCriticalSection.html) are probably the best option because they are power efficient and may be blocked for a long amount of time so they would use high CPU if they were a SpinLock instead
  - You should avoid locking in the audio thread AT ALL COSTS as done incorrectly, it can lead to audio stuttering where the audio thread is waiting for the holding thread
    - If you need to use a lock, try and use it in a way such that the audio thread can call tryLock instead so that the audio thread never blocks (this is how [BufferProducer](https://github.com/jameshball/osci-render-juce/blob/master/Source/concurrency/BufferProducer.h) [BufferConsumer](https://github.com/jameshball/osci-render-juce/blob/master/Source/concurrency/BufferConsumer.h) are implemented - the audio thread only ever tryLocks, letting the consumer stutter if they haven't released the lock in time.)
  - ScopedLocks (i.e. RAII-style locks) should be used everywhere when locks are used (example [here](https://github.com/jameshball/osci-render-juce/blob/069633a086bf5ac07b94c50b58ef227a9780ef85/Source/PluginProcessor.cpp#L496))
  
