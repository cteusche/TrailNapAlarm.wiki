### Unfinished sections of current design

* Getting an installation setup working to build the project onto the PocketBeagle

* Setting up the charging circuit with batteries and testing it with the prototype

* Building the final PCB design from kiCAD gerber files

* Designing housing for the device to be worn

* Testing the effectiveness of the algorithm in waking up a person at an optimal time

* Testing power consumption

* Testing the robustness of design in the field

### Known issues with current design

The various power supply voltages needed for the different sections of the circuit will need some work to consolidate for a portable device. Adapting something like the [supply circuitry on the openBCI cyton board](https://docs.openbci.com/Cyton/CytonSpecs/#openbci-cyton-board-circuit-schematic) might be the way to go.

### Alternative methods


### Further research and development

MNE-python has many advanced functions for brain wave analysis. One avenue for noise suppression that we looked at was using signal space projection. Signal space projection is a way of estimating the noise profile that you are trying to reject in order to increase the signal to noise ratio. There are two general ways to implement this: creating a projection of the "empty room" noise, such as recording the device while it is not being worn, or creating a projection based on signal artifacts you want to suppress, such as heartbeat, or eye movement. The [MNE website has much more information on how to implement these methods](https://mne.tools/stable/auto_tutorials/preprocessing/45_projectors_background.html).

