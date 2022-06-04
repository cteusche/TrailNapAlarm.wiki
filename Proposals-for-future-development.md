### Unfinished sections of current design


### Known issues with current design


### Alternative methods


### Further research and development

MNE-python has many advanced functions for brain wave analysis. One avenue for noise suppression that we looked at was using signal space projection. Signal space projection is a way of estimating the noise profile that you are trying to reject in order to increase the signal to noise ratio. There are two general ways to implement this: creating a projection of the "empty room" noise, such as recording the device while it is not being worn, or creating a projection based on signal artifacts you want to suppress, such as heartbeat, or eye movement. The [MNE website has much more information on how to implement these methods](https://mne.tools/stable/auto_tutorials/preprocessing/45_projectors_background.html).

