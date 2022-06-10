### Main areas of research

The main areas of research for this project were electroencephalography (EEG), sleep studies, and low-noise instrument amplification. The section on EEG will discuss the characteristics of useful signals, as well as the expected sources of noise when measuring those signals. The section on polysomnography will discuss the various EEG features which can be used to detect different stages of sleep. The section on low-noise amplification will discuss the circuitry involved in amplifying an EEG signal for measurement.

### Electroencephalography

Electroencephalography (EEG) is the measurement of brain waves via electrical activity. EEG signals from brain waves usually have an amplitude on the order of 10 - 100 &#956;V and a bandwidth of 0.1 - 50 Hz. Brain wave activity can be useful for detecting certain activities a person is engaged in, but there is often significant noise obscuring the useful EEG signals. 

Electrode sites FP1 and FP2 (on the forehead) were chosen since they are optimal for detecting heart rate, as well as sleep spindles and k-complexes during N2 stage [[[1]|Citations]].

The documentation for this project uses the term "epoch" to refer to 30 second segments of an EEG recording. This is standard within the sleep study research community, and built in to how the python libraries used in this project automatically segment EEG recordings for analysis.

Originally heart-rate monitoring was considered a potential method for sleep stage detection. This project focuses on using EEG signals for sleep stage detection, but there are new developments in using only heart-rate monitoring for this purpose. One such study provides a method for sleep stage detection using just a heart rate signal, with a theoretical recognition rate for N2 stage of 90% [[[3]|Citations]]. We did not pursue this method since we found less software resources available, however this method should be considered for future development of this project.

### Sleep studies

Non-Rapid-Eye-Movement (NREM) sleep is divided into 3 (sometimes 4) sleep stages, which progress from drowsiness into deep sleep before switching into REM sleep. These stages are accompanied by a series of frequency changes through dominant Alpha (8 - 12 Hz), Beta (12 - 38Hz), Theta (3 - 8Hz), and Delta (0.5 - 3Hz) waves. Stage 1 NREM sleep is best characterized by being easy to wake from and a reduction of Alpha waves in adults. At the transition between stages 1 and 2, the phenomena of vertex waves and sleep spindles will occur. At stage 2, eye movement will cease, low frequencies will dominate, and K-complex components will be present. As drowsiness deepens, the slow wave activity grows. Stage 3 will be denoted by the increasing presence of Delta waves.

<img width="650" src="https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/EEG.png">


One of the most easily measurable signs of sleep stage EEG activity is the presence of sleep spindles. These sudden, short signals occur in stages 2 and 3 of sleep. They are recognizable by their sigma frequency band (11-16 Hz) which lasts for less than 3 seconds at a time. An example of sleep spindles detected by YASA [[[5]|Citations]] is below.

[[https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/spindledetect.png|alt=spindle_detection]]

Research in sleep shows that 20 minute naps are more effective for performance than longer naps, and that sleep inertia occurs after 30 minutes. It also shows that stage 2 has a significant effect on short-term restorative effects, and that at least 3 minutes of stage 2 sleep can be beneficial to performance recovery [[[2]|Citations]]. This is an important point to consider for the design of this project.

### Low-noise instrument amplification

The amplification of electric potential across the skin to monitor EEG signals presents a unique set of problems.

* Narrow bandwidth with a high pass filter at a very low frequency (<1Hz)

* Relatively high resolution (16 - 24 bits)

* Input range that limits erroneous high amplitude noise

* Keeping track of amplitude adjustments and scaling along the signal chain in order to retain accurate readings

* High Common Mode Rejection Ratio (CMRR) for rejecting noise

* High input impedance to maintain an already low signal amplitude

These constraints are explained in further detail on [Bitbrain's website about EEG amplifiers](https://www.bitbrain.com/blog/eeg-amplifier).

Bitbrain also has [an article detailing the use of dry-electrodes](https://www.bitbrain.com/blog/how-to-select-dry-eeg-headset), which is a helpful summary of relevant information.

This project used passive electrodes, testing with adhesive "wet" electrodes and then with dry electrodes. Future development could look into the use of active electrodes, which could get a better fidelity signal.

* [Pre-amplifier Design for Active Electrodes in Single-Channel EEG Applications](https://kth.diva-portal.org/smash/get/diva2:1231997/FULLTEXT01.pdf) (pdf link)

* [Evaluation of a Low-cost and Low-noise Active Dry Electrode for Long-term Biopotential Recording](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5156995/)