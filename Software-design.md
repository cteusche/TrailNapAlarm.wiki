[[https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/timeseries_stages.png|alt=spindles]]

### Using the YASA Sleep Staging Algorithm

The sleep stage prediction of this device hinges on the [YASA sleep staging algorithm](https://github.com/raphaelvallat/yasa) developed by Raphael Vallat and Matthew P. Walker. Above is a visual representation of the output of using the YASA algorithm detecting sleep stages in one of our team members using the openBCI EEG recording hardware. The algorithm wasn't intended to be used in real time, so it's accuracy is somewhat diminished.

Developers for this project should become familiar with the YASA library through it's comprehensive [Jupyter notebook tutorials](https://github.com/raphaelvallat/yasa/tree/master/notebooks). The project relies mainly on YASA's [SleepStaging class](https://raphaelvallat.com/yasa/build/html/generated/yasa.SleepStaging.html). This class takes a raw EEG dataset and initializes a sleep staging instance. This project makes use of the predict() and predict_proba() methods in order to get predictions of detected sleep stages. The SleepStaging class requires at least 5 minutes of EEG data.

YASA's sleep staging algorithm was developed using a tree-based gradient-boosting classifier trained on more than 27,000 hours of sleep recordings. A wide variety of time-domain, frequency-domain, and contextual features were used to train the algorithm, based on thousands of human-scored sleep recordings. The namesake of the algorithm is its spindle detection algorithm, which uses three thresholds to detect sleep spindles: relative sigma power, covariance, and correlation. Sleep spindles are explained more in the [[summary of relevant research|Summary of relevant research]] section. Sigma frequencies occur in the 11-16 Hz range and their relative power is compared to the rest of the relevant frequency band (1-30 Hz). The moving correlation threshold uses a "12 to 15 Hz zero-phase FIR filtering with transition bands of 1.5 Hz at each side" ([from the notebook on spindle detection](https://github.com/raphaelvallat/yasa/blob/master/notebooks/01_spindles_detection.ipynb)).

The raw dataset that is the main argument of the SleepStaging instance is in the format of the "raw" object type defined in the [python MNE library](https://mne.tools/stable/index.html). This project has predefined functions for translating different forms of data storage formats into a raw object for analysis. They are located in the [buildRaw module](https://github.com/cteusche/TrailNapAlarm/blob/main/src/buildRaw.py). Since this device only has a single channel data stream, and the MNE raw object has a minimum of two channels, we simply copy the one channel to a second array and encode both to the raw format.

More information on the raw object and how to construct one can be found in the [MNE documentation on creating data structures from scratch](https://mne.tools/stable/auto_tutorials/simulation/10_array_objs.html). MNE-python is an invaluable resource, and should be explored for further development of this project.

<img align="right" width="250" src="https://user-images.githubusercontent.com/47804175/172032946-cd49d580-eefd-4105-86f2-432cd55a0d4c.png">

### Implementation in this project

The flow chart to the right illustrates the basic data flow algorithm used in this device. 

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