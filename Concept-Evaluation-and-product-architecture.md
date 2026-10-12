# TEAM Number - 09

**Product Architecture -**  
Activity 2(2.1 & 2.2) - 20 mins

## Activity 2.1 : Functional Clustering
### INTERACTIVE BIRD MODEL

| bird detection unit | control/interface unit | structure unit |
| :--- | :--- | :--- |
| sense person | power on/off | bird body |
| detect movement | start movement | supporting frame |
| send signal | indicate activity | shoulder pivot |
| **power management unit** | | |
| provide electrical power | | |
| store electrical power | | |
| distribute power | | |









| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Sensing and Control Subsystem |
| 2 | Wing Movement Mechanism |
| 3 | Bird Body and Supporting Structure |
| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Sensing and Control Subsystem |
| 2 | Wing Movement Mechanism |
| 3 | Bird Body and Supporting Structure |










### Subsystem 1

| | Subsystem 2 | Subsystem 3 | | Interaction Details |
| :--- | :--- | :--- | --- | :--- |
| **Spatial** | Route wires away from moving gears. | Head cutout for sensor line-of-sight. | | Receives obstacle distance data from the front sensor. |
| **Data** | PWM signals to control motor speed. | Distance data from sensor to Arduino. | | Receives obstacle distance data from the front sensor. |
| **Material** | Electrical wires providing power to motor. | Screws mounting Arduino to base. | | Mounts safely on the base away from gears. |

### Subsystem 2

| | Subsystem 1 | Subsystem 3 | | Interaction Details |
| :--- | :--- | :--- | --- | :--- |
| **Spatial** | Crank clears the Arduino height. | Wing arc clears side panels. | | Converts motor rotation into flapping arcs using linkages. |
| **Data** | none | none | | Clears the physical height of the Arduino board. |
| **Material** | none | Pivot pins anchoring rods to body. | | Connects to the frame through rigid pivot pins. |

### Subsystem 3

| | Subsystem 1 | Subsystem 2 | | Interaction Details |
| :--- | :--- | :--- | --- | :--- |
| **Spatial** | Base plate layout protects electronics. | Guide rails steer the slider rods. | | Supports the physical weight of the battery pack. |
| **Data** | none | none | | |
| **Material** | Base plate layout protects electronics. | Frame absorbs wing flapping vibrations. | | Absorbs cyclic vibrations from the flapping wings. |
