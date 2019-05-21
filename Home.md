A purpose of this Wiki is to discuss and document project code.

### Arduino Otto Core Libraries:

Otto Core Libraries is the code to be deployed to the user's Documents\Arduino\libraries directory, including: BatReader, EnableInterrupt, LedMatrix, Oscillator, Otto, OttoSerialCommand

Different and similar versions of Otto Core Libraries are currently included in multiple repositories and sub-projects, including: DIY, PLUS, ARMS, OttoHumanoid, X/OTTO_ROVER, X/OTTO_EXPLORER, MATRIX, Wemos, Wemos/Wemos D1 Mini

To resolve the need to maintain so many different deployments/versions, should the Otto core libraries be consolidated to a single "Core Libraries" repository?

Project Releases could include a (zipped) version of the Core Libraries that work with that release.

If a project needs a change that should not be part of the Core Libraries, then that project repository may be a good home for those changes.

Reference Information for Arduino Libraries:
* https://www.arduino.cc/en/Reference/APIStyleGuide
* https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5:-Library-specification
* https://www.arduino.cc/en/Hacking/LibraryTutorial
