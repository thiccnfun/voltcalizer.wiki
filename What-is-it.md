# Voltcalizer

### What is it?  
This is a project to create a configurable collar that can detect the amount of 'noise' the wearer is or isn't making, and run affirmative or corrective routines based on the pass/fail rate of the noise level.

### Current hardware:
- ESP32-dev board
- MX-FS-03V RF transmitter
- CH8803 shock collar
- Adafruit I2S MEMS Microphone Breakout
- piezo disc (currently unused)

### Long term goals:
- Explore implementing pitch detection and customize to the wearer's desired pitch range.
- Explore implementing a piezo disc to validate the wearer is or is not making noise, to try to avoid false positives from other sources of noise.
- Support additional devices such as the OSSM when running routine events.
- Would require additional software, but using ML to validate phrases or sounds the wearer is making.

### Implemented:
- Basic noise detection (db level)
- Collar communication
- Web based monitoring and control
- Routine settings and execution (beep, vibrate, shock)
- Optionally randomized values for routine and event settings (how long the user has to act, how long between events, collar strength/duration, etc)
- Support for multiple steps for affirmative and corrective events