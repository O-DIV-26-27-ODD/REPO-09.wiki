### Task 1 - Assign weights to the objectives

| Objectives | Weights |
| :--- | :---: |
| Safety | 7 |
| Ease of use | 6 |
| Portability | 3 |
| Use of standard | 6 |
| Cost | 4 |




| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Aesthetic** | 7 | 0 | Datum | - | + |
| **safety** | 6 | 0 | Datum | 0 | 0 |
| **Movement** | 8 | + | Datum | + | + |
| **Sensing** | 6 | ++ | Datum | ++ | + |
| **cost** | 3 | + | Datum | ++ | 0 |
| **Score(+)** | | **23** | **0** | **20** | **21** |
| **Score(-)** | | **0** | **0** | **7** | **0** |
| **Total** | | **23** | **0** | **13** | **21** |








| Design No. | Objective | Score Allocated | Justification for the Score |
| :---: | :--- | :---: | :--- |
| **1** | Aesthetic | 0 | Features a complex mechanical linkages similar to the datum, resulting |
| | safety | 0 | Uses standard, covered internal electronic components like the datum, |
| | Movement | 8 | The complex symmetrical linkage system, combined with a central linear |
| | Sensing | 10 | Includes an integrated ultrasonic sensor, providing active object |
| | cost | 3 | Standard electronic components and widespread use of easily sourced |
| **2** | Aesthetic | 0 | Simple and clear representation, but exposed mechanical linkages give it |
| | safety | 0 | Poses typical low risks associated with standard motors, wires, and |
| | Movement | 0 | Provides functional flapping motion via a servo motor and traditional |
| | Sensing | 0 | A passive model with no integrated sensors. All movements are |
| | cost | 0 | Utilizes standard hobbyist components and materials for its primary |
| **3** | Aesthetic | 7 | The unfinished body and visible mechanisms reduce the overall visual |
| | safety | 0 | The exposed moving parts require additional protection. |
| | Movement | 8 | The servo motor, gears and connecting rods enable wing movement. |
| | Sensing | 6 | The IR sensor detects nearby objects and can trigger wing |
| | cost | 6 | The servo motor, gears, acrylic sheets and rechargeable battery |
| **4** | Aesthetic | 7 | The bird has an attractive appearance with a well-shaped body and |
| | safety | 0 | The moving wing joints and connecting rods require additional |
| | Movement | 8 | The geared motor, central crank and connecting rods provide effective |
| | Sensing | 6 | The ultrasonic sensor detects nearby objects and can activate the wing |
| | cost | 0 | The overall cost needs further evaluation based on the components |
<img width="1600" height="1188" alt="jpeg" src="https://github.com/user-attachments/assets/9dd0587d-4a22-4f5d-900e-2eb3f2c33425" />







### Activity 2.1 : Functional Clustering
#### INTERACTIVE BIRD MODEL

| bird detection unit | control/interface unit | structure unit |
| :--- | :--- | :--- |
| sense person | power on/off | bird body |
| detect movement | start movement | supporting frame |
| send signal | indicate activity | shoulder pivot |
| **power management unit** | | |
| provide electrical power | | |
| store electrical power | | |
| distribute power | | |





### Activity 2.2 : Subsystem List

| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Sensing and Control Subsystem |
| 2 | Wing Movement Mechanism |
| 3 | Bird Body and Supporting Structure |





### Subsystem 1

| Spatial | Subsystem 2 <br> Route wires away from moving gears. | Subsystem 3 <br> Head cutout for sensor line-of-sight. | Interaction Details <br> Receives obstacle distance data from the front sensor. |
| :--- | :--- | :--- | :--- |
| **Data** | PWM signals to control motor speed. | Distance data from sensor to Arduino. | Receives obstacle distance data from the front sensor. |
| **Material** | Electrical wires providing power to motor. | Screws mounting Arduino to base. | Mounts safely on the base away from gears. |

### Subsystem 2

| Spatial | Subsystem 1 <br> Crank clears the Arduino height. | Subsystem 3 <br> Wing arc clears side panels. | Interaction Details <br> Converts motor rotation into flapping arcs using linkages. |
| :--- | :--- | :--- | :--- |
| **Data** | none | none | Clears the physical height of the Arduino board. |
| **Material** | none | Pivot pins anchoring rods to body. | Connects to the frame through rigid pivot pins. |

### Subsystem 3

| Spatial | Subsystem 1 <br> Base plate layout protects electronics. | Subsystem 2 <br> Guide rails steer the slider rods. | Interaction Details <br> Supports the physical weight of the battery pack. |
| :--- | :--- | :--- | :--- |
| **Data** | none | none | |
| **Material** | Base plate layout protects electronics. | Frame absorbs wing flapping vibrations. | Absorbs cyclic vibrations from the flapping wings. |

