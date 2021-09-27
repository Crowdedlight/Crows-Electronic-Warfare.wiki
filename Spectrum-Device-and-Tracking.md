The spectrum device is capable of tracking, listening and jamming depending on antenna and source. It can be used for various cases for tracking objects, jammers or units. It can also be used as a "detector" by setting the signal source range to like 0.5 meters. 

# Use 

## Different antennas
The spectrum device has three different antennas which covers different frequency ranges:  
* **Military Antenna:** Frequencies from: 30-389 MHz. Mainly used for detecting radio communication with TFAR or with the RadioChatter module put on AI. 
* **Experimental Antenna:** Frequencies from: 390-500 MHz. Mainly used to track signals set by zeus or drones.  
* **Jamming Antenna:** Frequencies from: 433-440 MHz. Used for jamming UGVs.

## Controls
**left-mouse:** Holding it down will activate either listening to a signal or the jammer depending on antenna type  
**scroll-wheel:** Will move the selected frequencies around. Used to listen/jam the right signal.   
**middle-mouse:** Clicking will zoom in and show the selected frequencies. Makes it easier to see if multiple signals are overlapping or right next to each other.   
**shift + middle-mouse:** Resets the zoom to the frequencies visible to the equipped antenna.   

## Listening
Using the experimental or military antenna on frequencies that belongs to drones or the RadioChatter module makes it play voice lines or sounds to simulate you listening to the radio/signal. If the strength is not enough you will hear garbled sound instead. 

## Jamming
UGV drones can be jammed with a jammer antenna. By default, all UGV vehicles will broadcast a signal between 434MHz and 440MHz. By activating the antenna on the signal with left-mouse button when there is enough signal strength the drones AI will be disabled. The signal has to be higher than -40 for jamming to be possible. As long as you keep having the jammer activated the drone will just stand still where it is and do nothing. So if you jam it and move past it, and stop the jam, the drone will continue with what it was doing before. However, if the drone already spotted you and went into combat, when you stop jamming it will still be in combat. 

**NOTE**: When a drone is firing the machine gun it happens in bursts. When you apply the jamming and the AI is halted, it will still finish the round of burst fire before stopping.  

## Notes for zeus
* Frequencies will keep showing until either removed by zeus, object is deleted, or object is dead.
* Each frequency is unique, so if you use the same frequency twice, only the last entry will be shown.
* Remember you can hide/show the helping text for what units or objects have signals/sounds/jamming activated, with the keybind of `ctrl+shift+i`. (Keybind can be changed in controls). 
* The EMP will remove the active antenna on the spectrum device, but the spectrum device is "hardened" and will thus not be removed.

## Disable spectrum code for mission makers
If you wish to disable the code controlling the Spectrum Device to use your own, then it can be disabled in addon settings or by setting ``crowsEW_spectrum_spectrumEnable = false;``

## Images
![20210926143246_1](https://user-images.githubusercontent.com/7889925/134808185-765b827f-780d-435e-a16e-6094ebca9990.jpg)
![20210926142810_1](https://user-images.githubusercontent.com/7889925/134808142-5e232b85-128b-4363-840c-d1f12eaf3964.jpg)

