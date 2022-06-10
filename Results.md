## Results as of June 2022

### Deliverables

* Functioning prototype:
    * Amplifier circuit with bandpass filter stages
    * Signal limiting to protect ADC input
    * ADC sends digital signal to PocketBeagle at specified sample rate
    * PocketBeagle receives digital signal and writes to storage in specified format

* Functioning offline [analysis software](https://github.com/cteusche/TrailNapAlarm/tree/main/src):
    * Offline, since it hasn't been tested on the full device yet
    * Receives file path in the format specified by the functioning prototype
    * Performs analysis in simulated real-time
    * Output is reasonable and similar to the output obtained from using the openBCI cyton board

* [kiCAD design files](https://github.com/cteusche/TrailNapAlarm/tree/main/kicad) for a full PCB of the prototype
    * Has not been tested

* Documentation 
    * Design details of the [[software|Software design]] and [[hardware|Hardware design]]
    * Parts list and BoM
    * User manual for getting started with using this design
    * [[Summaries of relevant research|Summary of relevant research]] and [[proposals for future development|Proposals for future development]]
    * Final report for the project

### Results of testing

After getting our prototype to run, we compared the output of our program getting data from it with that of our program getting data from the openBCI cyton board.

<img width="800" src="https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/comparisonfig.png">

This is a segment of the time series data from both devices in a waking state recording. Further analysis should be done on both recordings to rigorously determine the differences in noise levels. Cross-Correlation can be used to determine the alignment, and STFT to find the power distribution for each frequency component and compare them between signals can then be used to find the differences in frequency content.

Our team member, Dang, was our professional sleep subject. The following figures represent the output of our use of the YASA algorithm in our software to detect sleep stages. The data were collected on separate occasions. The methods of the software are explained more in the [[Software design]] section, as well as in the [readme file under the src/ directory](https://github.com/cteusche/TrailNapAlarm/blob/main/src/readme.md). In the figures below, each row is an iteration in the analysis.py program loop, which runs each time a file is read by the program. The analysis can't run with less than 5 minutes of data. With each new file, the dataset increases in size by one epoch, which is 30 seconds long, so the program runs, at most, once every 30 seconds. Each column represents a single epoch, which is the same set of recorded data, in each iteration of the program.

The possible predicted strings are ['W', 'N1', 'N2', 'N3', 'R'] where 'W' means awake, 'N1', 'N2', 'N3' are N1, N2, and N3 stages of sleep, and 'R' is the Rapid Eye Movement (REM) stage.

This visualization helps us see the volatility in YASA's predictions given a short dataset with little context on which to run. For instance, for the first epoch of the first row in the openBCI recording, the predicted sleep stage is 'N1', while for the same epoch in row 2, the predicted sleep stage is 'W' for awake, which is what we would expect for the beginning of a recording. This why the software was written to only start counting detected 'N2' stages after a certain minimum sleep duration, and to not count detected 'N2' stages after a certain buffer limit. Constraining the counted predictions to the latter half of the middle (indicated by "Counted N2 stages" below) prevents more unreliable predictions from affecting YASA's accuracy.

<img width="800" src="https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/openbci_algo_results.png">

Output of the YASA algorithm using the openBCI cyton board to collect data.

<img width="750" src="https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/Ourdevice_algo_results2.png">

Output of the YASA algorithm using our prototype to collect data.

The few results we were able to gather indicate that YASA, although not designed to work in real-time, or on short datasets, could be useful in predicting N2 stage sleep for naps, and therefore result in a viable design for the purposes of this project. Further testing of these results compared to the openBCI device should be made, in order to determine a more rigorous measure of the prototype's accuracy resulting from differences in the hardware.
