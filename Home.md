# Development setup

- Get an IDE setup: Visual Studio for Windows, or Xcode for macOS
  - For Visual Studio, make sure you download the relevant add-ons for C++ development
- Clone this repo
- Follow this [JUCE tutorial](https://docs.juce.com/master/tutorial_create_projucer_basic_plugin.html) on getting started with JUCE for audio plugins
  - Any steps where it says to create a project with Projucer, just ignore and open the already-created `osci-render.jucer` file
  - Make sure you setup the optional plug-in debugging

# Getting to grips with JUCE and the code base

- These tutorials are AMAZING for learning JUCE https://juce.com/learn/tutorials/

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
  
