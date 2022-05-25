This page details the initial project overview from January 2022.

## Research

Three initial paths of research for design planning:



#### 1. how to detect sleep stages from various bio-signals
* EEG, ECG, EOG, EMG, skin temp, SpO2
    * for instance, EEG sleep stages are associated with low frequency (0.1-8Hz)
* Find relevant resources
    * Reach out to experts
        * EEG data
        * EEG probes (circuit design)
    * Choose BCI software to use
        * Design development
        * Embedded development
#### 2. sensor design
* choosing specific components and getting usable signals from them
* since some design choices aren't using EEG, should we focus on other sensors first?
* purchase an appropriate smartwatch to develop on (optional). Even if we don't end up going that direction, we'll have something to compare to.
* purchase an existing EEG sleep monitor headset (optional)
* Prototype hardware
* Data collection
    * Streaming data
    * storage for later analysis
#### 3. DSP design
* Handling streaming data to computer (for prototyping) and later for embedded device
* using what we learn from (1) to make detection algorithms
* Filtering and detection algorithms
    * For pre-recorded data
    * For real time data
    * How to implement on embedded systems
    * Kinds of expected noise
* Event design
    * When is the best time/state to detect sleep stages?
    * When is the best time/state to wake most people?
        * Specifically trail runners (or athletes)


## Design:

#### Device choices:



* Should we have two parallel development teams?
    * HRV, other sensor types
    * EEG, EOG
* Early prototype
    * Uses easy to acquire components
    * Minimal EEG signals
    * headband:
        * Two electrode points for each datastream channel (FP1 and FP2 create one channel)
    * Records data for analysis
* App that utilizes existing tech
    * Fitbit
    * Apple watch
    * Some EEG headset (openBCI)
* Wearable watch-like device (single unit)
    * HRV, skin temp, SpO2 sensors
    * Limited accuracy
* Wearable device around head (single unit)
    * HRV, skin temp, SpO2, EEG, EOG
    * Bulky
* Wearable head/wrist devices (two units)
    * HRV, skin temp, SpO2, EEG, EOG
    * Requires communication (e.g. Bluetooth)

#### Hardware:



* MCU choice
    * Minimize size, maximize processing power
    * Choose board for prototype, chip for product?
    * ESP32
    * PiZero
    * PocketBeagle
* ADC
    * Doesn’t need to be super fast (relatively) ~200 Hz
* Sensors
    * HRV/ECG
    * Skin temperature
    * SpO2
    * EEG
    * EOG
    * EMG
    * Accelerometer?
* Power
    * Battery
* Wireless communication?
* Alarm system
    * Vibration
    * Sound
* Screen?
    * OLED/LCD
* Power button?
    * Once on, runs without user prompting

#### Software:



* Firmware
* DSP
    * Filtering
    * Event detection
    * Develop algorithms/filters in python, implement with C++ on chip
* GUI
    * No user interaction, but possibly a rotating display of information?
    * Statistics displayed in real time?
* Does the device have modes?
    * “Sleep” mode when it detects the runner is active
    * “Awake” mode when it detects the runner is resting
    * “Active” mode when it detects they are in a sleep stage
    * “Debrief” mode right after sleep where screen shows stats?


## Parts:

Things we need for sure:



* EEG probes/electrodes
* ECG/EMG probes

Things we may need:



* Components to build a cheap board:
    * AD 620 instrumentation amplifier (consider buying a spare)
    * 3130 CMOS op amp (2)