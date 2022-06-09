[[https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/timeseries_stages.png|alt=spindles]]

### Using the YASA Sleep Staging Algorithm

The sleep stage prediction of this device hinges on the [YASA sleep staging algorithm](https://github.com/raphaelvallat/yasa) developed by Raphael Vallat and Matthew P. Walker. Above is a visual representation of the output of using the YASA algorithm detecting sleep stages in one of our team members using the openBCI EEG recording hardware. The algorithm wasn't intended to be used in real time, so it's accuracy is somewhat diminished.

Developers for this project should become familiar with the YASA library through it's comprehensive [Jupyter notebook tutorials](https://github.com/raphaelvallat/yasa/tree/master/notebooks). The project relies mainly on YASA's [SleepStaging class](https://raphaelvallat.com/yasa/build/html/generated/yasa.SleepStaging.html). This class takes a raw EEG dataset and initializes a sleep staging instance. This project makes use of the predict() and predict_proba() methods in order to get predictions of detected sleep stages. The SleepStaging class requires at least 5 minutes of EEG data.

YASA's sleep staging algorithm was developed using a tree-based gradient-boosting classifier trained on more than 27,000 hours of sleep recordings. A wide variety of time-domain, frequency-domain, and contextual features were used to train the algorithm, based on thousands of human-scored sleep recordings. The namesake of the algorithm is its spindle detection algorithm, which uses three thresholds to detect sleep spindles: relative sigma power, covariance, and correlation. Sleep spindles are explained more in the [[summary of relevant research|Summary of relevant research]] section. Sigma frequencies occur in the 11-16 Hz range and their relative power is compared to the rest of the relevant frequency band (1-30 Hz). The moving correlation threshold uses a "12 to 15 Hz zero-phase FIR filtering with transition bands of 1.5 Hz at each side" ([from the notebook on spindle detection](https://github.com/raphaelvallat/yasa/blob/master/notebooks/01_spindles_detection.ipynb)).

The raw dataset that is the main argument of the SleepStaging instance is in the format of the "raw" object type defined in the [python MNE library](https://mne.tools/stable/index.html). This project has predefined functions for translating different forms of data storage formats into a raw object for analysis. They are located in the [buildRaw module](https://github.com/cteusche/TrailNapAlarm/blob/main/src/buildRaw.py). Since this device only has a single channel data stream, and the MNE raw object has a minimum of two channels, we simply copy the one channel to a second array and encode both to the raw format.

More information on the raw object and how to construct one can be found in the [MNE documentation on creating data structures from scratch](https://mne.tools/stable/auto_tutorials/simulation/10_array_objs.html). MNE-python is an invaluable resource, and should be explored for further development of this project.

<img align="right" width="270" src="https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/dataFlowDiag.png">

### Implementation in this project

The flow chart to the right illustrates the basic data flow algorithm used in this device. The PocketBeagle startup routine begins a python program which starts receiving the data stream from the ADC. It writes from the buffer into WAV files in 30 second segments and continues until interrupted. Upon writing to a WAV file, it pipes the filename to the analysis.py program, which concatenates each WAV file it receives. YASA requires at least 5 minutes of data to run, so analysis.py needs at least 10 WAV files before it runs YASA. Since YASA was developed to work on a full night of sleep data, and because its sleep stage prediction of any single segment depends on the context of the segments before and after it, the predicted stage of any one segment is unreliable even after the required 5 minutes. 

In studies of EEG signals, a recording is commonly segmented into 30 second periods called epochs. The predict() method of a SleepStaging instance outputs an array where each element is a string containing the sleep stage prediction for that epoch. The possible predicted strings are ['W', 'N1', 'N2', 'N3', 'R'] where 'W' means awake, 'N1', 'N2', 'N3' are N1, N2, and N3 stages of sleep, and 'R' is the Rapid Eye Movement (REM) stage. Even just 3 minutes of N2 sleep is associated with performance increases, while sleep inertia sets in after 30 minutes of sleep [[ [2] | Citations]]. Using this, we can set a threshold to wake a person up, and a maximum nap limit in case the threshold is not met.

The predictions are more reliable once stage N2 sleep sets in, but without setting a minimum sleep duration, the program could still trigger prematurely based on unreliable predictions at the start. This is why a minimum nap time and an N2 threshold are built in to the program. Both of these values are set at the top of the analysis.py program and can be reset easily. The N2 threshold is the number of 30 second segments which are required to be detected as N2 stage before the program triggers the user to wake up. The program prevents counting any detected N2 stages before the minimum nap time, which minimizes the effect of unreliable predictions based on too little data.

In the figure below, each row is an iteration in the analysis.py program loop, which runs each time a file is read by the program. The analysis can't run with less than 5 minutes of data. With each new file, the dataset increases in size by one epoch, which is 30 seconds long, so the program runs, at most, once every 30 seconds. Each column represents a single epoch, which is the same set of recorded data, in each iteration of the program.

<img width="800" src="https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/algo_results.png">

The above results are from running sleep EEG data collected with the openBCI device through our software's implementation of YASA. A comparison of this result with one from using our own prototype can be found in the [[results section|Results]]. This visualization helps us see the volatility in YASA's predictions given a short dataset with little context on which to run. For instance, for the first epoch of the first row in the openBCI recording, the predicted sleep stage is 'N1', while for the same epoch in row 2, the predicted sleep stage is 'W' for awake, which is what we would expect for the beginning of a recording. This why the software was written to only start counting detected 'N2' stages after a certain minimum sleep duration, and to not count detected 'N2' stages after a certain buffer limit. Constraining the counted predictions to the latter half of the middle prevents more unreliable predictions from affecting YASA's accuracy.

A description of each python program file can be found under [src/readme.md](https://github.com/cteusche/TrailNapAlarm/blob/main/src/readme.md)

### PocketBeagle
See [[PocketBeagle OS]] wiki Page

### Analog to digital conversion


### Startup program


### Directory structure for data storage

```
├── src
│   ├── python files
├── res
│   ├── data
│   │   ├── generatedData
│   │   ├── yasaDatasets
│   │   ├── sessions
│   │   │   ├── currentsession
│   │   │   │   ├── unread_epoch01.wav
│   │   │   ├── prevsessions
```

When the PocketBeagle boots up, it runs a startup program that begins reading voltages from the ADC at a rate of 128 Hz and writes in 30 second increments using WAV format to the "currentsession" directory. The WAV format is efficient with storage space and includes the sample rate in the file.