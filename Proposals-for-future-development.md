### Unfinished sections of the current design

* Getting an installation setup working to build the project onto the PocketBeagle

* Setting up the charging circuit with batteries and testing it with the prototype

* Building the final PCB design from kiCAD gerber files

* Designing housing for the device to be worn

* Testing the effectiveness of the algorithm in waking up a person at an optimal time

* Testing power consumption

* Testing the robustness of design in the field

### Known issues with current design

The various power supply voltages needed for the different sections of the circuit will need some work to consolidate for a portable device. Adapting something like the [supply circuitry on the openBCI cyton board](https://docs.openbci.com/Cyton/CytonSpecs/#openbci-cyton-board-circuit-schematic) might be the way to go.

We were having issues with debian on the PocketBeagle that resulted in the shared internet connection over USB ceasing to function, which prevented our ability find a streamlined set of dependencies on which to run our software.

We intended to have a method of easily installing the required software to the PocketBeagle in the same way that mini-forge easily installs the required libraries for development on the computer, as detailed in the readme file under Project Status. An alternative method for this could be to utilize Docker and build a pre-made container for the system which would work on any system that can run the Docker application. There are some resources that indicate this might work for this situation:

* [Tutorial: Docker on Embedded Systems (Raspberry Pi & Beagleboard)](https://lemariva.com/blog/2018/05/tutorial-docker-on-embedded-systems-raspberry-pi-beagleboard)

* [Using Docker on Beaglebone Black](https://community.element14.com/members-area/personalblogs/b/blog/posts/using-docker-on-beaglebone-black)

* [Install Docker Engine on Debian](https://docs.docker.com/engine/install/debian/)

### Alternative methods

As discussed in the [[Summary of relevant research]] section, heart-rate monitoring has become a viable alternative method for sleep stage detection. We found a couple of python libraries developed for this:

* [Sleep stage prediction with raw acceleration and photoplethysmography heart rate data derived from a consumer wearable device](https://academic.oup.com/sleep/article/42/12/zsz180/5549536)
    * Their github includes an implementation on Apple Watch: https://github.com/ojwalch/sleep_classifiers

* [SleepECG](https://github.com/cbrnr/sleepecg) is a python-based sleep-stage classification algorithm developed in part by the same person who developed YASA.

### Further research and development

MNE-python has many advanced functions for brain wave analysis. One avenue for noise suppression that we looked at was using signal space projection. Signal space projection is a way of estimating the noise profile that you are trying to reject in order to increase the signal-to-noise ratio. There are two general ways to implement this: creating a projection of the "empty room" noise, such as recording the device while it is not being worn; or creating a projection based on signal artifacts you want to suppress, such as heartbeat, or eye movement. The [MNE website has much more information on how to implement these methods](https://mne.tools/stable/auto_tutorials/preprocessing/45_projectors_background.html).

