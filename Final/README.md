# Frankenstein Heart wants a Hug

**Demi Hu, Jaclyn Pham, Viktor Radev, Jaclyn Vasudha**

# Concept
The Frankenstein Heart Wants a Hug is a robotic heart that crawls around a room seeking warmth, regardless if source is living or not. It is an art piece that explores the vulnerability of the human heart, as demonstrated by a machine, when it seeks comfort and connection.

**Core Interaction Loop:** A thermal camera (IR Array) atop the heart sweeps an 120-degree scan around a room, checks for the angle at which the hottest temperature was detected, and moves the leg motors to walk towards that direction. The heart continuously scans and updates its movement direction. Participants interact by observing it, touching, following, or leading it, and by reacting or interpreting its behavior. 

## Final Video
[![Watch the video](https://img.youtube.com/vi/UF-X_p3PvVo/maxresdefault.jpg)](https://www.youtube.com/watch?v=UF-X_p3PvVo)

## Final Images

<img width="2976" height="1680" alt="image" src="https://github.com/user-attachments/assets/1b0a3683-583a-4b32-826c-96013aab8ce4" />

<p>
<img width="33%" height="2976" alt="image" src="https://github.com/user-attachments/assets/c70a06b2-c03e-4f09-a935-6a6334b00ac6" />
<img width="33%" height="2976" alt="image" src="https://github.com/user-attachments/assets/8ca28756-30ea-4c30-8c68-13dd971b6801" />
<img width="33%" height="2976" alt="image" src="https://github.com/user-attachments/assets/6514490d-5a45-4042-b671-8684937915f6" />
</p>

## Team
| Name | Role |
| :--- | :--- |
| Jaclyn | Heart cage; version 1 of the model and the moving mechanism; documentation |
| Viktor | Model design, from the custom chassis through v11; final assembly with Demi and Vasudha |
| Vasudha | Assembly, including the final model with Viktor and Demi |
| Demi | System architecture, thermal scanning and drive control code; final assembly with Viktor and Vasudha |

# Process

## Concept
Early thinking treated the heart as a creature rather than a display object. Sketches and material tests asked:

- How does a heart look when it is also a walker?
- What materials feel vulnerable rather than industrial?
- How can walking feel intentional, not only mechanical?

The initial concept also imagined the participants would actively help reassemble the heart after it randomly fell apart, but this proved to be difficult to implement. However, we still saw this effect unintentionally as the final robot occasionally fell over in live demos, eliciting reactions like pity or endearment from the participants, several of whom stopped to help set the robot upright.

<img width="2400" height="1350" alt="image" src="https://github.com/user-attachments/assets/2914ef19-de34-4d0b-ba94-0c64a57e5c29" />

Early iterations explored different walking mechanisms like using **actively actuated joints**, which would require a servo motor at each joint. However, this idea would likely require a lot more power draw, as well as more complex modeling for the leg chassis design.

Instead, we turned to Theo Jansen's **Strandbeests** as inspiration for leg mechanics. The Jansen linkage only requires the rotation of a central axle, but the legs move in an organic, almost spider-like way, which was perfect for a sort of creepy mechanical-but-alive identity we hoped to evoke with the final design. However, most Strandbeest designs we found online were only meant to walk forward, and we did not find any with separately-driven Left-Right axles for turning.

As a **fallback plan** in case Jansen linkages were too delicate for turning, we planned to simply create a two-wheel drive, but with spiderlike shapes on the wheel so it didn't appear as a plain circle.



### Build timeline

The course scheduled concepts for November 9, team formation for November 11, working sessions for November 16 and 18, the functional check-off during the week of December 1, the showcase for December 7, and the write-up for December 14.

| Stage | What the team did |
| --- | --- |
| Concept and sketches | Jaclyn developed the storyboard. The team explored warmth as the interaction and drew the sensor layout, motors, supports, bearings, and leg pivots. |
| Heart cage and first physical prototype | Jaclyn built the cage and first moving mechanism. The team used a plastic Strandbeest-style toy to see how a crank and repeated linkages produce a walking gait and tried carrying the mesh heart on the early mechanism. |
| Printable reference | Printed a [Spider Robot from MakerWorld](https://makerworld.com/en/models/1265317-spider-robot) to study printable joints, frame layout, and how the crank couples to the legs. |
| Custom design | Viktor used both builds as references for the custom chassis. Across 11 revisions, he split the left and right drives, adjusted stance and spacing, and developed a frame around the sculpted heart. |
| Electronics development | Demi tested the thermal sensor and pan servo, mapped readings to the OLED, and connected the selected heat direction to the two motors. |
| Fabrication and presentation | The team selected v11 to print and laser-cut. Vasudha, Demi, and Viktor assembled the final robot. The team presented it on December 7 and collected floor and hallway footage. |

### Parts needed

| Parts needed | What to gather |
| --- | --- |
| Early prototypes | Yellow walking toy and MakerWorld spider prints. |
| V11 frame and legs | PLA for the printed chassis, wings, cranks, rods, spacers, and arms. Nominal 3 mm red acrylic for 12 leg assemblies, four links per leg. |
| Hardware | Two outer ball bearings, chassis fasteners, and 48 Chicago screw sets. The assembsly guide specifies 24 sets with 8 mm barrels and 24 with 6 mm barrels for its reference stack. |
| Electronics | ESP32, DRV8833 dual motor driver, two TT gear motors, AMG8833 thermal sensor, 9g microservo, SSD1306 OLED, wiring, and an external power supply. |
| Heart cage | Sculpture mesh, PCB tubes, and beads, as documented by Jaclyn. |

### Process: System Architecture
**Lead: Demi Hu**

**Iteration 1: Raspberry Pi 5**
We researched and purchased sensors and conducted our first hardware system tests using a Raspberry Pi 5.

In our initial test, [heattest.py](./heattest.py), we ran the IR array and visualized its readings on an OLED display. Although the IR array has a resolution of only 8 × 8, we interpolated the readings to create a smoother spatial representation. Since our OLED had a wide horizontal resolution of 128 × 32 pixels, we displayed the scan results in slices to construct a thermal panorama.

In [servotest.py](./servotest.py), we tested the servo sweeping loop from 0–120 degrees. We experimented with different sweeping speeds, unidirectional and bidirectional scanning, and locking onto the highest heat angle versus continuously sweeping.

We ultimately chose to have the servo complete a sweep before turning to face the direction of the highest detected temperature. This gave the impression that the robot was actively "looking" in that direction, making its subsequent leg movements appear more intentional and directly connected to the heat scan.

We then integrated both functionalities into [heattest.py](./heattest.py), which became the combined Raspberry Pi 5 version of the program.

**Iteration 2: ESP32-S2 Mini**

We switched to an ESP32-S2 Mini as our controller because it was more compact and lightweight than the Raspberry Pi 5. Our program was largely deterministic and ran locally, so it did not require significant computational power.

We developed [esp_heatseek.ino](./esp_heatseek/esp_heatseek.ino) to migrate and test the thermal scanning, servo control, and OLED visualization on the new microcontroller.

We then integrated two DC gear motors, a dual motor driver, and an external 5V power supply. We first connected the complete electronic system to the Strandbeest kit, where it successfully walked and turned. The first version had a large disparity between motor power when turning, causing the the robot to veer sharply as soon as it detected heat at the far left or right, so we tuned the values until the robot could turn gradually and smoothly. This allowed us to validate the integration between thermal sensing and locomotion before transferring the electronics to our custom chassis. 

We developed [frankensteinheart.ino](./frankensteinheart/frankensteinheart.ino), which combined the thermal scanning and OLED visualization with the motor control logic. In this iteration, the robot walked for a few steps, stopped to scan its surroundings, and then resumed walking toward the detected heat source. The intention was to create a distinct two-stage behavioral cycle so observers could clearly perceive the robot "making a decision" about where to walk.

Although this iteration initially worked well, we later encountered intermittent brownouts in the system. Restarting the DC motors introduced sudden spikes in current demand, which likely caused the supply voltage to drop below the microcontroller's operating threshold, resulting in unexpected resets and interruptions to the robot's operation.

As a fallback, we developed [frankensteinheart_workingdemo.ino](./frankensteinheart_workingdemo/frankensteinheart_workingdemo.ino), which became the version used in our final demonstration. In this version, the thermal scanning loop and leg motors operated concurrently. Rather than stopping and restarting the motors during each scanning cycle, the system adjusted the relative motor speeds and directions to steer the robot toward the detected heat source while maintaining continuous locomotion.

This approach reduced repeated motor startup current spikes and improved the reliability of the system, although it made the distinction between sensing and decision-making less visually apparent.

**Electronics and Supplies**

| Component | Quantity | Purpose |
| --- | --- | --- |
| ESP32-S2 Mini | 1 | Main microcontroller for sensing, processing, and motor control |
| DRV8833 dual motor driver | 1 | Independent speed and direction control of the two DC motors |
| TT DC gear motor | 2 | Drives the left and right leg mechanisms |
| AMG8833 8 × 8 IR thermal sensor | 1 | Detects the spatial distribution of heat |
| 9g microservo | 1 | Rotates the thermal sensor across a 120-degree scanning range |
| SSD1306 128 × 32 OLED display | 1 | Visualizes the thermal scan as a panorama |
| External 5V power supply | 1 | Supplies power to the motor system |
| Connecting wires | As needed | Connects the electronic components |

### Process: Chassis
Lead: Viktor Radev

The team sketched different chassis designs with consideration for sensor placement after we finalized what parts we needed.
<img width="1240" height="1565" alt="image" src="https://github.com/user-attachments/assets/ca0321c4-5a5e-4226-b13f-b79a8d52b5f0" />
<img width="2904" height="2244" alt="image" src="https://github.com/user-attachments/assets/ab930ac0-1ad9-437b-85a9-7482c2d0e9e7" />
<img width="2904" height="2244" alt="image" src="https://github.com/user-attachments/assets/f417bca2-305b-4838-a910-2263a12127aa" />
<img width="2904" height="2244" alt="image" src="https://github.com/user-attachments/assets/e71c58fc-630b-454c-bda3-564d1058aa66" />
<img width="2904" height="2244" alt="image" src="https://github.com/user-attachments/assets/06cdab19-df79-48f9-8fb7-cf171ba878e1" />

Iteration 1: Jaclyn Pham


### Process: Heart Cage
Lead: Jaclyn Pham





heatseek.py: Runs thermal camera motor in a continuous sweep between 0-120 degrees, checks for the angle at which the hottest temperature was detected, and returns this to the movement logic script.
