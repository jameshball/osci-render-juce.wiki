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

# Oscilloscope music / digital audio random points

- Audio is stored/recorded in 'discrete' samples, the rate at which they are recorded is the sample rate
  - 'discrete' in quotations because in reality, everything is floating points
- For oscilloscope music, a larger sample rate leads to significantly better image quality on an oscilloscope
- A stereo audio sample, consisting of one sample for the left channel and one for the right channel, is in the range -1 to 1
- A L/R audio sample is the same as an X/Y coordinate 
- Audio and vector graphics are both the same signal and are both parametric equations

# Core audio thread loop explanation

This will be explaining [processBlock()](https://github.com/jameshball/osci-render-juce/blob/069633a086bf5ac07b94c50b58ef227a9780ef85/Source/PluginProcessor.cpp#L453), starting at the main sample loop and skipping over anything not that important.

- First, the lengthIncrement is updated
  - This controls the drawing increment that is made for each sample to control how fast the overall image is being drawn
  - E.g. if the sample rate was 192000 Hz, and the total length of the image to be drawn was 5.0, and we wanted to draw the image at 400 Hz (note A), then the length increment should be set to 400 * 5 / 192000 so that the shape is drawn 400 times per second
- Check whether the current image to render (AKA the file or parser) is a sample parser
  - Sample parsers are files that return samples one-by-one and where you don't know the image you are drawing in advance
  - Currently, .lua files are the only files that are sample parsers as the lua script defines the sample that is returned at each step
  - Regular parsers return a vector of Shapes (known as the frame) which can be drawn to the screen, e.g. for an SVG this would be the lines/curves (each line/curve is a shape) that make up the SVG
- If it's a sample parser, then just get the next sample
- If it's not a sample parser, then calculate the 'drawingProgress', which is the percentage of the current shape that has been drawn, and then pass this to the `nextVector` function of the shape that returns the point at which the percentage drawn occurs. E.g. if you have a line, then `line->nextVector(0.5)` will return the midpoint of that line. Similarly `nextVector(0)` is the start and `nextVector(1)` is the end.
  - This point is part of many points that trace out the shape
  - The X/Y point is also the L/R channels for this audio sample
- Next, apply all the audio effects to the audio sample
  - Think of this as just taking in the sample, doing something to it, and returning the modified sample
  - The order in which these are applied matters! In the interface, you can drag around some of the effects to change their order (called precedence on the [Effect class](https://github.com/jameshball/osci-render-juce/blob/master/Source/audio/Effect.h))
- Then, scale the audio samples by the volume
- Clip the audio samples to the range [-threshold, threshold] (threshold=1 by default)
- Write the audio samples to the audio producer so that other threads (usually stuff related to GUI) can do processing on the audio
  - This does a lot behind the scenes, better explained by looking at the comments in the files [here](https://github.com/jameshball/osci-render-juce/tree/master/Source/concurrency)
- If we are rendering images rather than just drawing samples (i.e. for frame parsers) then increment the amount of the shape that we drew (using `lengthIncrement` from before)
- Calculate whether we should start the next frame or not (for frame parsers) depending on how much of the image we have drawn
  - Usually, this is just when we have drawn the entire image, but the trace max effect stops this early and only draws part of the image
- Assuming we have finished this frame, update the current frame by pulling from the frame buffer (lock-free thread-safe queue)
  - If there is no frame available, just re-render the current frame
  - After updating the frame, if the trace min effect is being used, increment how much of the shape we have drawn until the trace min percentage is reached
    - This has the effect of skipping the first traceMin% of the frame

In a separate thread to the processing above, there is also a [FrameProducer](https://github.com/jameshball/osci-render-juce/blob/master/Source/parser/FrameProducer.cpp) thread that is always running and rendering new frames.

For .svg and .txt this is trivial and is literally just copying a vector of shapes and pushing it to the frame buffer using [addFrame](https://github.com/jameshball/osci-render-juce/blob/069633a086bf5ac07b94c50b58ef227a9780ef85/Source/PluginProcessor.cpp#L404). However, for .obj files, they can be a lot more expensive to render as they are dynamic (i.e. they can rotate/move). Hence why we want this being done in a separate thread. It also means that if processing is extremely expensive, i.e. slower than the audio thread, then we simply have a low-framerate rendering of the image because it infrequently pushes to the frame buffer rather than the alternative of stuttering audio.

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
- There are many other threads running at the same time for various reasons, such as processing audio data to update the GUI
  - If any GUI updates need to be made from a thread that isn't the Message thread (you can check this by calling [this](https://docs.juce.com/master/classMessageManager.html#accd7b539b31d809c30685b3d49327322)) then you MUST asynchronously update this on the GUI thread
  - The most common way of doing this is using [AsyncUpdater](https://docs.juce.com/master/classAsyncUpdater.html) which is just an abstract class that you inherit
    - You implement [handleAsyncUpdate()](https://docs.juce.com/master/classAsyncUpdater.html#a446f3af793131f8772329f1f8b526578) and the code in here is ALWAYS run on the message thread
    - Then, to trigger this update, just call triggerAsyncUpdate() on some other thread (this call is thread-safe)
    - No time guarantees are given for when this update will occur (to a user on the GUI it will seem instant, in general) 
    - Example class that uses this is [here](https://github.com/jameshball/osci-render-juce/blob/069633a086bf5ac07b94c50b58ef227a9780ef85/Source/audio/PitchDetector.h#L7)
  - You can also use something like a [Timer](https://docs.juce.com/master/classTimer.html) if you need to update the component periodically on the Message thread
    - Example of this [here](https://github.com/jameshball/osci-render-juce/blob/069633a086bf5ac07b94c50b58ef227a9780ef85/Source/components/VolumeComponent.h#L62)
  
