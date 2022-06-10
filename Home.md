Welcome to the TrailNapAlarm wiki!

### Executive Summary

The purpose of this project was to design and test a wearable device which can monitor the wearer’s stages of sleep and wake them from a short (10-20 minute) nap after N1 stage sleep, but before REM. This requirement puts the optimal time of awakening during the N2 stage of sleep [[[2]|Citations]].

The device should fit within a lightweight and unobtrusive headband or hat that passively monitors a person’s brain waves while worn. It works without user interaction. The device monitors via two electrode probes within the headband on the forehead at locations FP1 and FP2 [[ [1]|Citations ]] and a reference probe connected to the earlobe. The device continuously monitors brain wave signals while in operation.
These signals are passed to a microcontroller within the headband to process and detect when the user is sleeping, and what stage of sleep they are currently in. It allows the user to sleep for a minimum nap duration (set as 8 minutes) before checking whether 3 minutes of stage N2 sleep has occurred.  

It allows the user to sleep for roughly 15 minutes (starting from N1 stage detection, but including at least 5 minutes of stage N2), but no longer than 30 minutes. The user is then awoken using a small vibrating motor and sound.

### Table of Contents

* [System requirements](https://github.com/cteusche/TrailNapAlarm/wiki#system-requirements)
* [[Summary of relevant research]]
* [[Initial project overview|Initial Project Overview]]
* [[Hardware design]]
* [[Software design]]
* [[PocketBeagle OS]]
* [[Results]]
* [[Testing|Testing]]
* [[Proposals for future development]]
* [[Licenses]]
* [[Citations]]

### System requirements 
Based on our Industry Sponsor's initial Project Proposal

> “The goal of this project is to build a device that monitors a runner’s sleep and wakes them up after sleep stage N1, before they fall into a REM sleep pattern.”

* Must detect different sleep stages.
* Must reliably wake person after N1 but before REM stage
* Must be small, non-invasive, light, water-proof, easy to use, and have no on-off or other switches.
* Must be ultra-low power
* Must be battery powered
    * Batteries should last 3 days
    * Should be rechargeable over USB
* May be two devices which should connect wirelessly

### Project Overviews

View the [[results|Results]] of the project as of June 2022.

View the [[initial Project Overview here|Initial-Project-Overview]]. This section is a summary of the initial plan for the project in January 2022.