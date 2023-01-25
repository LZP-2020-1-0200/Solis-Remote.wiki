Helpers are handy files that contain specific functions too large or generic for any specific file
## Translator
Contains a function that is used to transform points from one anchor space to another
- Uses `numpy` for matrix transforms
- Has implemented basic unit testing to ensure functionality

## Configuration
Holds generic information like font sizes and serial port configuration data

## Port finder
Before starting the app this file's functions are called to locate serial ports for loopback and the stage controller (PRIOR)
- If no ports were found, it defaults to last used ports
  - This can occur if the SOLIS script is turned on, because it blocks 2 of the ports
