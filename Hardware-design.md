[[https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/CapstoneEEGL0_L1.png|alt=blockdiag]]

## Amplification circuit

The amplification circuit was chosen based on a research paper detailing a "portable cost-effective EEG data acquisition system" [[[4]|Citations]]. The circuit has a total gain of 15548 and a second order analog filter with a bandpass between 0.16 Hz and 47 Hz.

[[https://github.com/cteusche/TrailNapAlarm/blob/main/res/figures/docFigs/portableEEG_diag.png|alt=schematic]]


# Notes

### AD620
Gain of 23.

### Filter stage
Bandpass 0.16 Hz and 47 Hz. Gain of 26. 
> Designed with "TLC274, which is a quad amplifier with high impedance
and low noise."


## Test Plans

- Possible use of RF chamber to reduce 60Hz noise
- Possible use of testing with FFT hold to get better idea of noise
- 





## Notes - ???
- ±1V reference for ADC rails and opamp to clip to. Can use zenner for 1V reference? Maybe viltage divide 3.3V from PocketBeagle to 1V.

### Case
- oring on plastic board. Metal sheet on top as heatsink. Backside holes for electrodes.

### ADC setup


```
w 0x01 0x83B1, 0b1000_0011_1011_0001,
w 0x01 0xB183, 0b1011_0001_1000_0011,
Single Conversion. ±6.144 V. 128 SPS.  Alert on done.
w 0x02 0x 
r 0x00
```

### Test signal limiting

- Exact numbers for voltage rails.
- Use of diodes.
- Issues with excessive smoothing.

Voltage as 5.6v. No diodes. No smoothing with test range of sin and square waves.

### Record ADC


## Todo
- Algorithm
	- Install yasa on pocketbeagle
	- Write accumulation algoritm
	- Test procesing data on pocketbeagle
- ADC sampling
	- Figure out circuit rails for sampling. Possibly use middle point of 3.3V for reference.
	- Write accurate timer with Linux API. `create_timer()`
	- Use alert signal from ADC
		- Configure for alert when read.
		- Interrupt to read on alert.
	- Add Clamping circuit/diodes to use ±2V sample range safely for higher precision.
- Buzzer Notifications
	- [x]Circuit for PWM output of buzzer control through transitor.
	- [ ] Improve Volume control
	- Create sounds
	- Create way to play async
- Make Recordings with ADC
	- Nick can process recordings.
- Power Supply design and finalization
- Battery test and use
- Device sleep and low power state
- Interrupts for wake and sample ready alert
- KiCad model of circuit.

## Battery and Charging

https://learn.bela.io/using-bela/bela-techniques/powering-bela/
> If you want the LiPo battery to recharge while the board is powered over USB, you additionally have to connect a 10k resistor between P2.15 and P2.16. To check the battery is charging

## Power Supply Rails

We provide the following supply rails.
- 12.0 V  Vbat                 (Exact Value TBD)
- 10.0 V  V+   Positive Rail   (Exact Value TBD)
-  5.0 V  Vg   Virtual Ground
-  1.8 V  Vref Reference for shifter.
-  5.7 V  Vref Reference for positive shifter. (needed since BBP GND at 5 V.

Note: If Vg is at 3.6 then ADC will be safe durring initialization.

Todo: Replace supply output capacitors with smaller values?

Note: Previous desing LT1117 needs 10 V input range to function. LM317 is better.

### Problems with the PocketBeagle Power

PocketBeagle board ground is at 5V relative to supply ground. PocketBeagle Vcc is at 8.3 V relative to supply ground. This makes mixing the grounds while charging difficult. We are unable to merge the pocketbeagle ground and the supply ground. Probably this will go away when portable.

https://forum.beagleboard.org/t/pocketbeagle-power-problems/2250

## Initial Amplification and Noise Removal

## Fitering and Additional Amplification

## Clamping voltage range

Our signal is limited to 1.8 Vpp and shifted into the GND - 1.8 V range for sampling by the ADC. [Limter](https://en.wikipedia.org/wiki/Limiter) used diodes to enforce a maximum voltage difference relative to the Vg rail. Note to pick a leading resistor to keep the diode current reasonable when limiting.

Afterwards the [Clamper Circuit](https://en.wikipedia.org/wiki/Clamper_(electronics)) Shifts the limited signal from the Vg ± 0.9 V range to GND - 1.8 V range. This is done with a large voltage sepa

## Shifting voltage to ADC range

Testing and verification. Look at shifting of waves in our frequency range. 1 Hz - 47 Hz Check that amplitude is not heavily incorrect.

Capacitor choice matters most at low frequencies as they get attenuated more. Todo: Look into what a higher quality capcitor does.

- Measured: Sin @ 1Hz ±1V with   1µF -> 0.60 Vpp
- Measured: Sin @ 1Hz ±1V with  10µF -> 1.36 Vpp
- Measured: Sin @ 1Hz ±1V with 100µF -> 1.48 Vpp **Picking this one.**
- Measured: Sin @ 1Hz ±1V with   1mF -> 1.48 Vpp

### Test: Check Wave Presence

On function generator output a Sin wave 3 Vpp and sweep frequency over 1 Hz - 47 Hz range. Function Generator inputs into Limiter stage. Check that Vpp is not degraded. Probe/Mirror output of function generator. Probe output of clamper stage. Load [setup file](https://github.com/cteusche/TrailNapAlarm/blob/main/openchoice/TestCheckClamperOutput.set) into scope. Zoom in range for long frequencies.

![Clamper Ouptut with 30 Hz wave](https://github.com/cteusche/TrailNapAlarm/blob/main/openchoice/TestCheckClamperOutput.bmp)


## ADS1115 ADC

- PocketBeagle 3.3v supply powers the ADC
- LDO for 1.65v reference connected to circuit ground.
- Diodes on ASD1115 chip can handle GND-0.3 and VCC+0.3 with total range (3.3+0.3+0.3)/2 = ±1.95
- For onboard ADC use ±0.9V setup.

## User Notification

### Buzzer

- NPN Transistor 2222N
- 2x 1kΩ

### Vibration Motor

**Todo**

## Term Definitions
- BBP :: Beagle Pocket
- Vpp :: Voltage Peak to Peak

