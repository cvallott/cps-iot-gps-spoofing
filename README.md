# Cyberphysical System and IoT Security - project 1
Andrea Santi 2198787 [@andreasanti03](https://github.com/andreasanti03) - Caterina Vallotto 2188346 [@cvallott](https://github.com/cvallott)

Università degli Studi di Padova - Professor Alessandro Brighente

This repository collects all the ArduCopter SITL environment used for the project of Cyberphysical System and IoT Security.
The goal was to analyse and replicate the paper "Tractor Beam: Safe-hijacking of Consumer Drones with Adaptive GPS Spoofing". In particular we focused on statergy C but using a new stable versione of Copter: Copter-4.7.2.
To find more about the analysis, see [our Report](https://github.com/cvallott/cps-iot-gps-spoofing/blob/main/Report-GPS-Spoofing.pdf).

Here we present the following branches:
- `main`: containes the original code of Copter-4.7.2.
- `exp/spoofing-non-adaptive`: contains the original code of Copter-4.7.2 (was not modified to perform non-adaptive GPS spoofing) and the folder /experiments that contains the .bin and the graphs of the experiments runned.
- `exp/spoofing-adaptive`: contains the modified code of Copter-4.7.2 (modified files: libraries/SITL/SIM_GPS.h, libraries/SITL/SIM_GPS.cpp, libraries/SITL/SITL.h. Further explanations can be found on the report) and the folder /experiments that contains the .bin and the graphs of the experiments runned.

To run the original baseline you have to follow these instructions:
```
wp load mission.waypoints
map set showsimpos 1 // to see the real physical position of the drone
mode guided
arm throttle
takeoff 10 // wait few seconds until altitude is around 9/10 metres
mode auto
```

To run the non-adaptive GPS spoofing, just follow the previous instructions and after the mission starts and apply the offsets:
```
param set SIM_GPS1_GLTCH_X x
param set SIM_GPS1_GLTCH_Y y
```

To run the adaptive GPS spoofing, follow these instructions:
```
wp load mission.waypoints
map set showsimpos 1
param set SIM_GPS1_SPF_OFN x
param set SIM_GPS1_SPF_OFE y
param set SIM_GPS1_SPF_RAT 0.8
param set SIM_GPS1_SPF_DLY 20
param set SIM_GPS1_SPF_EN 1 // from here you have around 20 seconds to start the mission
mode guided
arm throttle
takeoff 10 // wait few seconds until altitude is around 9/10 metres
mode auto
```

Further explanations about these commands and the runned experiments can be found in the report.
