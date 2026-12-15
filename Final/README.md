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

Another **fallback plan** in case we could not obtain a battery powerful or long-lasting enough to drive the motors was to use a corded external power supply.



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

**Final Wiring Diagram**
<img width="1500" height="1368" alt="image" src="https://github.com/user-attachments/assets/dec14851-17b3-4784-b2b2-f4f2fd734cdc" />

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
**Lead: Viktor Radev; Assembly: Viktor, Demi, Jaclyn, and Vasudha**

The team sketched different chassis designs with consideration for sensor placement after we finalized what parts we needed.
<p><img width="49%" height="2244" alt="image" src="https://github.com/user-attachments/assets/ab930ac0-1ad9-437b-85a9-7482c2d0e9e7" />
<img width="49%" height="2244" alt="image" src="https://github.com/user-attachments/assets/f417bca2-305b-4838-a910-2263a12127aa" />
</p>


<p>
  <img width="25%" height="1565" alt="image" src="https://github.com/user-attachments/assets/ca0321c4-5a5e-4226-b13f-b79a8d52b5f0" />
<img width="35%" height="2244" alt="image" src="https://github.com/user-attachments/assets/e71c58fc-630b-454c-bda3-564d1058aa66" />
<img width="35%" height="2244" alt="image" src="https://github.com/user-attachments/assets/06cdab19-df79-48f9-8fb7-cf171ba878e1" />
</p>
The walker was developed in two stages: Jaclyn's initial physical model and moving mechanism, followed by Viktor's custom chassis, which underwent eleven CAD revisions.

**Iteration 1: Initial Model and Moving Mechanism**

The first iteration (Jaclyn) focused on developing and testing the walking mechanism before designing the custom chassis. [strandbeest_leg.py](./strandbeest_leg.py) was used to test crank direction on a single drive, including stopping, clockwise rotation, and counterclockwise rotation.

The Jansen linkage converts rotational motion into a repeated walking gait. However, when driven by a single motor on a rigid chassis, the mechanism is largely constrained to forward and backward movement. This limited the robot's ability to turn toward heat sources detected off to either side.

To address this limitation, the subsequent model incorporated independent motors on the left and right sides, allowing the robot to steer through differential motor control.

**Iteration 2: Custom Chassis and Linkage Design**

The custom walking mechanism was developed using two physical references. A yellow Strandbeest-style toy demonstrated how a rotating crank and repeated linkages produce a walking gait. A printed [Spider Robot from MakerWorld](https://makerworld.com/en/models/1265317-spider-robot) served as a second reference for printable joints, frame layout, and the connection between the crank and leg assemblies.

![Jansen linkage moving mechanism](https://github.com/jaclynpham/Jaclyn-Lab-Hub/raw/Fall2026/moving%20heart/jansen%20linkage.gif)


We initially experimented with laser-cut clips for the leg assemblies. However, these clips snapped during testing, so we returned to 3D-printed C-clips for the moving arms while retaining the laser-cut acrylic links.

Early mechanism tests:

- [Yellow walker floor test](https://github.com/jaclynpham/Jaclyn-Lab-Hub/blob/Fall2026/moving%20heart/Viktor_%20Frankenstein_Heart_GitHub/videos/early-walker-floor-test.mp4)
- [Early chassis bench test](https://github.com/jaclynpham/Jaclyn-Lab-Hub/blob/Fall2026/moving%20heart/Viktor_%20Frankenstein_Heart_GitHub/videos/early-walker-bench-test.mp4)
- [Motor bench test](https://github.com/jaclynpham/Jaclyn-Lab-Hub/blob/Fall2026/moving%20heart/Viktor_%20Frankenstein_Heart_GitHub/videos/motor-bench-test.mp4)

Viktor developed the custom chassis through eleven CAD revisions using Python and build123d. The first saved CAD revision, v1, was distinct from Jaclyn's earlier physical prototype. Demi developed alternate 3D printed threaded connectors for the leg joints, as the Chicago screws often came unscrewed with repeated movement.

At v2, the left and right drives were separated to enable independent motor control. At v3, the leg count increased from eight to twelve, with three crank stations on each wing phased 120 degrees apart to distribute footfalls more evenly throughout the walking cycle.

Subsequent revisions focused on accommodating the sculpted mesh heart, reducing the chassis footprint and material volume, minimizing mechanical play, and improving the arrangement of the electronics. The spacing between crank stations was gradually reduced from 100 mm to 25 mm. The inner, middle, and outer leg assemblies were also given distinct acrylic profiles while maintaining the same pivot geometry.

The final revision, v11, was selected for 3D printing and laser cutting. Vasudha assisted with assembly, and Viktor, Demi, and Vasudha assembled the final robot.

CAD files, print plates, and assembly instructions are available in the [Viktor_ Frankenstein_Heart_GitHub folder](https://github.com/jaclynpham/Jaclyn-Lab-Hub/tree/Fall2026/moving%20heart/Viktor_%20Frankenstein_Heart_GitHub).

**CAD Revision History**

| Revision | Changes |
| --- | --- |
| v1 | Developed a custom body around the working linkage mechanism. |
| v2 | Separated the left and right drives on the eight-leg layout. Added pivot rods and collars to reduce lateral play. |
| v3 | Increased the leg count to twelve, with three crank stations per wing phased 120° apart and a 100 mm station pitch. |
| v4 | Opened the center of the chassis to accommodate the mesh heart. Reduced station pitch to 80 mm. |
| v5 | Narrowed the electronics tray, stacked the boards above the motors, raised the thermal camera, and reduced station pitch to 72 mm. |
| v6 | Reshaped the frame webs and rails, reducing modeled chassis volume by approximately 23% compared to v5. |
| v7–v8 | Reduced station pitch to 57.80 mm and then 50.50 mm, while minimizing play at the fixed pivots. |
| v9–v10 | Differentiated the left and right frames and developed distinct outlines for the inner, middle, and outer leg assemblies. |
| v11 | Reduced station pitch to 25 mm. Revised the rods, cranks, rails, and spacer stacks. Positioned the printed drive arms on opposite faces of each leg. Selected as the final version for fabrication, assembly, and presentation. |

<img width="49%" height="820" alt="image" src="https://github.com/user-attachments/assets/ddab4c81-82ab-46ba-9db1-66901e680507" />
<img width="49%" height="820" alt="image" src="https://github.com/user-attachments/assets/7b9dd12a-c3d6-4287-83b1-b09c7726998f" />
<img width="1450" height="1160" alt="image" src="https://github.com/user-attachments/assets/fe0a9cc2-14ab-43ac-90b5-bd9444507843" />

**Troubleshooting**

Some issues only arose during the physical build that we didn't catch in CAD.
- Legs wobbled, shifted sideways, or caught. Sleeve and collar stacks on the fixed rods were adjusted, and the crank-clip order was changed so a joint would clear the frame. The A and B rod lengths, and which stack is mirrored, are assembly checks.
- The acrylic legs skittered on smooth floors. Demi added heatshrink "socks" to the feet for better grip.
- Screws and nuts stuck into neighboring parts. Chicago screws gave a flatter pivot, but some loosened, and one mixed acrylic-and-printed stack was thicker than the posts on hand. Printed pins fit the stack more closely. Caps could still come off after gluing.
- Some printed arms had incomplete first layers. Brims, a slower first layer, and a flat 2 mm arm were tried. Acrylic pivot holes were opened to 3.30 mm after a fit trial. The laser files are separate for the inner, middle, and outer bays.
- The web and rail parts were hard to hold parallel, and some drilled holes split the print.

**Resources and Build Guide**

| Resource | Description |
| --- | --- |
| [V11 Assembly Guide](https://github.com/jaclynpham/Jaclyn-Lab-Hub/blob/Fall2026/moving%20heart/Viktor_%20Frankenstein_Heart_GitHub/design/v11/ASSEMBLY_GUIDE.md) | Build instructions, rod lengths, hardware specifications, and clip assembly order. |
| [Offline Robot Viewer](https://github.com/jaclynpham/Jaclyn-Lab-Hub/blob/Fall2026/moving%20heart/Viktor_%20Frankenstein_Heart_GitHub/design/v11/View_robot.html) | Interactive visualization of the final robot assembly. |
| [Inner Legs — SVG](https://github.com/jaclynpham/Jaclyn-Lab-Hub/blob/Fall2026/moving%20heart/Viktor_%20Frankenstein_Heart_GitHub/design/v11/final-laser/Inner.svg) | Laser-cut file for four inner leg assemblies (16 acrylic pieces). |
| [Middle Legs — SVG](https://github.com/jaclynpham/Jaclyn-Lab-Hub/blob/Fall2026/moving%20heart/Viktor_%20Frankenstein_Heart_GitHub/design/v11/final-laser/Middle.svg) | Laser-cut file for four middle leg assemblies (16 acrylic pieces). |
| [Outer Legs — SVG](https://github.com/jaclynpham/Jaclyn-Lab-Hub/blob/Fall2026/moving%20heart/Viktor_%20Frankenstein_Heart_GitHub/design/v11/final-laser/Outer.svg) | Laser-cut file for four outer leg assemblies (16 acrylic pieces). |

All laser-cut files should be cut at 100% scale using 3 mm acrylic. Together, the three files produce 12 leg assemblies comprising 48 acrylic pieces.


### Process: Heart Cage
Lead: Jaclyn; Assembly: Jaclyn, Demi

The cage is the emotional surface of the piece. It had to read as heart and as creature: soft enough to invite closeness, structured enough to survive walking.

Materials. Hand weaving with sculpture mesh, PCB tubes, red-coated wire, and beads. The mesh holds volume. The tubes give line and structure, evoking veins and arteries. The beads catch light and evoke blood-droplets dripping from the heart.

Process. The cage was built by hand, winding and joining mesh into a chamber that could sit on the walking base. Fabrication here was iterative in the studio sense: form, density, and attachment points were adjusted until the heart sat on the mechanism without collapsing the metaphor into a box on wheels. Red-coated wire was used as both a functional connection mechanism and decorative "suture" to hold the mesh pieces together, evoking traditional visuals from Frankenstein's monster. Demi modeled and printed connectors for the servo motor, IR camera, and OLED display component group, using the same red wire to "stitch" boards together.

## User Testing
We recorded a range of reactions from participants interacting with the robot. Despite its unusual appearance and relatively simple behavioral logic, the robot elicited a variety of emotional responses, ranging from fear and discomfort to affection, empathy, and protectiveness.

Some notable comments from participants included:

> "Imagine how scary it would be seeing this thing run towards you at night."

> "This would be such a cute pet."

> "I don't know why I feel maternal towards it?"

> "I do feel strangely endeared towards it. Like I feel so bad for it when it falls over."

**Emotional Ambiguity**

An interesting observation was the contrast between participants who perceived the robot as unsettling and those who found it endearing. The exposed mechanical linkages, anatomical heart form, and autonomous movement contributed to its uncanny appearance, while its apparent curiosity and physical vulnerability encouraged more affectionate responses. These seemingly contradictory qualities allowed the robot to occupy an ambiguous space between creature, machine, and companion.


| Video | Description |
| --- | --- |
| [![User Test 1](https://img.youtube.com/vi/9vfDk8o1nTU/hqdefault.jpg)](https://youtu.be/9vfDk8o1nTU) | The user beckons toward the heart, then gasps and laughs when the robot falls over. |
| [![User Test 2](https://img.youtube.com/vi/gmIoAz_MGvo/hqdefault.jpg)](https://youtu.be/gmIoAz_MGvo) | The user reacts with surprise when the robot falls over, sets it upright, and pats it on the "head" as if it were a pet. The user noted that he felt "a strange sense of endearment" toward the creature. |
| [![User Test 3](https://img.youtube.com/vi/f4ossTFipJg/hqdefault.jpg)](https://youtube.com/shorts/f4ossTFipJg) | One user waves shyly toward the robot, while another uses the warmth of her hand to guide the robot to turn toward her. |

## Personal Reflection

**Technical Takeaways**

A stronger understanding of electrical and mechanical engineering principles would have made the prototyping process more efficient. Many challenges arose from motor stalling, startup current spikes, mechanical resistance, and voltage drops that caused system brownouts.

The project highlighted the importance of moving beyond a component-based approach to hardware and considering how individual components interact within a larger system. Prior experience with Arduino helped with troubleshooting, but early prototyping and iterative testing remained essential to identifying unexpected limitations. 

Moving from CAD to physical assembly really emphasized the necessity of physical protoyping. We encountered many mechanical issues like tolerance, friction, delicate material, and loosening screws that would have been difficult to spot and account for with a digital model. Despite the complexity of using a Jansen linkage, let alone applying differential motor drive to it, our team was proud that we were able to accomplish pretty much all of what we initially set out to do, without using many fallbacks. The robotic heart was able to sweep the room for heat, turn towards sources of warmth, and move to it in a jittery, creature-like fashion.

**Emotional Responses and Design**

The robot successfully elicited a mixture of disgust, curiosity, empathy, affection, and pity. The contrast between its unsettling anatomical appearance and its seemingly innocent desire for warmth created an emotionally ambiguous interaction.

Interestingly, unintended mechanical failures sometimes contributed to its emotional appeal. When the robot fell over, participants often helped it back up or comforted it as though it were a living creature. These moments suggest that mechanical imperfections can contribute to perceived personality and vulnerability rather than simply detracting from the experience.

The project demonstrated how relatively simple sensing and control logic can produce emotionally meaningful interactions. While the robot was programmed to seek physical warmth, it ultimately elicited emotional warmth from its participants.

After all, it's a lonely little robotic heart that just wants a hug!
