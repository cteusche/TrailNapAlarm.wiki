[[https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/CapstoneEEGL0_L1.png|alt=blockdiag]]

## Amplification circuit

![EEG Amplifier Circuit](https://user-images.githubusercontent.com/1904795/172957979-e0650c91-3544-49ab-8cf0-d9d5cec7f971.png)

The amplification circuit was chosen based on a research paper detailing a "portable cost-effective EEG data acquisition system" [[[4]|Citations]]. The circuit has a total gain of 15548 and a second-order analog filter with a bandpass between 0.16 Hz and 47 Hz.

[[https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/portableEEG_diag.png|alt=schematic]]


The AD620 Low-Noise Instrument Amplifier has a small profile, low power consumption, and low input bias current, which makes it useful for biomedical devices.

As implemented in the circuit above, the AD620 has a gain of 23.

### Filtering and Additional Amplification

Bandpass 0.16 Hz - 47 Hz. Gain of 26. 
> Designed with "TLC274, which is a quad amplifier with high impedance
and low noise." [[[4]|Citations]]

Each stage of the 2nd order filter has a calculated gain of 26.

### Driven Right Leg circuit (DRL)

[[https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/drl_ckt.png|alt=drivenrightleg]]

A driven right leg circuit is used in biomedical devices to reduce common-mode interference. In this device, the DRL is connected between the RG pins of the AD620 and an earlobe of the user. This connection reduces the effects of electromagnetic interference, such as power line noise. The connection to the body can be placed elsewhere, but this device was tested with an ear clip. The datasheet for the AD620 shows an example of its use in an ECG system, similar to ours:

[[https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/AD620_example.png|alt=ad620]]

## PocketBeagle pinout setup

<img width="700" src="https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/PB_pinout.png">

The pins labeled with cyan indicate alternate pinouts used for the breadboard prototype and not the PBC design.

### Problems with the PBB Power

PBB's ground is at 5V relative to supply ground when connected by USB to a desktop computer. PBB's Vcc is at 8.3 V relative to supply ground. This makes mixing the grounds while charging difficult. We are unable to merge the PBB ground and the supply ground. Probably this will go away when portable.

https://forum.beagleboard.org/t/pocketbeagle-power-problems/2250

### Shifting voltage to ADC range

Use diodes to limit signal voltage to ±0.9V.

Our signal is limited to 1.8 Vpp and shifted into the GND - 1.8 V range for sampling by the ADC. The [limiter](https://en.wikipedia.org/wiki/Limiter) uses diodes to enforce a maximum voltage difference relative to the Vg rail. A leading resistor is used to keep the diode current reasonable when limiting.

Afterward, the [Clamper Circuit](https://en.wikipedia.org/wiki/Clamper_(electronics)) Shifts the limited signal from the Vg ± 0.9 V range to GND - 1.8 V range.

### Testing and verification

We used an input sine wave from the signal generator in our frequency range [1 to 47 Hz] to observe shifting above the limited amplitude. Capacitor choice matters most at low frequencies as they get attenuated more. 

- Measured: Sin @ 1Hz ±1V with   1µF -> 0.60 Vpp
- Measured: Sin @ 1Hz ±1V with  10µF -> 1.36 Vpp
- Measured: Sin @ 1Hz ±1V with 100µF -> 1.48 Vpp **Picking this one.**
- Measured: Sin @ 1Hz ±1V with   1mF -> 1.48 Vpp

On the function generator, output a sine wave 3 Vpp and sweep frequency over 1 Hz - 47 Hz range. Function Generator inputs into Limiter stage. Check that Vpp is not degraded. Probe/Mirror output of function generator. Probe output of clamper stage. Load [setup file](https://github.com/cteusche/TrailNapAlarm/blob/main/openchoice/TestCheckClamperOutput.set) into scope. Zoom in range for long frequencies.

<img width="700" src="https://github.com/cteusche/TrailNapAlarm/blob/main/openchoice/TestCheckClamperOutput.bmp">

Clamper output with a 30Hz, 3Vpp sine wave

### Sampling data ADS1115 ADC

- PBB 3.3v supply powers the ADC
- LDO for 1.65V reference connected to circuit ground.
- Diodes on the ASD1115 chip can handle GND-0.3 and VCC+0.3 with total range (3.3+0.3+0.3)/2 = ±1.95
- For onboard ADC use ±0.9V setup described above.

## Power

<img width="700" src="https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/power_rails.PNG">

### Battery and Charging

https://learn.bela.io/using-bela/bela-techniques/powering-bela/
> If you want the LiPo battery to recharge while the board is powered over USB, you additionally have to connect a 10k resistor between P2.15 and P2.16. To check the battery is charging

Note: If Vg is at 3.6V then ADC will be safe during initialization.

Note: Previous design LT1117 needs a 10V input range to function. LM317 is better.

## User Notification

### Buzzer

- NPN Transistor 2222N
- 2x 1kΩ

## Breadboard prototype

### Power Supply Rails

We provide the following supply rails.
- 12.0 V  Vbat                 (Exact Value TBD)
- 10.0 V  V+   Positive Rail   (Exact Value TBD)
-  5.0 V  Vg   Virtual Ground
-  1.8 V  Vref Reference for shifter.
-  5.7 V  Vref Reference for positive shifter. (needed since PBB GND at 5 V).





