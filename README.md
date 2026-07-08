<div align="center">
  <img src="assets/banner.svg" alt="Project Banner" width="100%">
</div>
# V.I.S.A.G.E. - Voice-Interactive Synthetic Automaton with Generative Expression

![Project Banner](images/page_1_img_3.png)

## Project Overview
V.I.S.A.G.E. is a pioneering platform that merges cutting-edge robotics with sophisticated AI, pushing the boundaries of embodied intelligence. Engineered with 21 Degrees of Freedom (DOF), this highly expressive animatronic head articulates a broad spectrum of human facial expressions with remarkable precision to create lifelike interactions.

## Motivation
The desire to bridge the expressiveness gap in robotics. Current humanoid robots suffer from limited emotional range, passive interaction patterns, and unnatural visual cues (e.g., poor eye contact and tracking). V.I.S.A.G.E. combines highly expressive animatronics with intelligent AI to bridge this gap, creating a truly engaging and responsive robot.

## Problem Statement
Current human-robot interaction lacks emotional depth due to hardware limitations and reactive, passive software. There is a need for an emotionally intelligent interaction framework where a robot can naturally replicate human emotions, understand contextual cues, and generate dynamic responses.

## Objectives
- Engineer a high-fidelity facial articulation system capable of nuanced emotion.
- Integrate advanced AI to foster natural and intelligent interactions.
- Provide smooth compliant actuation mimicking biological motion.
- Develop a scalable platform for future sensory and AI add-ons.

## Features
- **21 Servo-Driven DOF**: Individually controlled servos for lifelike expression.
- **Full Articulation**: Control over neck, eyes, eyelids, eyebrows, lips, jaw, and tongue.
- **Emotionally Intelligent**: Mimics subtle shifts to overt expressions.
- **Smooth Compliant Actuation**: Fluid, natural movements avoiding jerky transitions.

## Applications
- Human-Robot Interaction Research
- Embodied AI and Intelligent Assistants
- Animatronics for Entertainment and Education
- Social Companion Robotics

## System Architecture
V.I.S.A.G.E. integrates core Data Structures & Algorithms concepts to achieve real-time expressive robotics:
- **Arrays**: Used for servo angles, constraints, and expression presets (e.g., eyeTarget[], eyeLimits[][]).
- **Queues & State Machines**: Command processing, blink sequences, and expression execution follow a structured FIFO or event-driven flow.
- **Tree Structure**: Hierarchical architecture: Head -> Eyes/Brows/Mouth -> Sub-components.
- **Hashing & Search**: Fast command lookup and future RAG-based semantic search.

## Working Principle
The system runs a 60 FPS servo update loop using an Ease() smoothing algorithm for natural transitions. A blink state machine and expression engine drive dynamic facial animation. Predefined emotion profiles enable rapid expressive changes, while idle-life behaviors create subtle eye micro-movements and natural blink timing.

## Hardware Used
- **Microcontroller**: Seeed Studio XIAO (SAMD21 / ESP32 variant)
- **Actuators**: 2x PCA9685 16-channel, 12-bit servo drivers (21 channels currently used)
- **Power**: 5V 10A Switched-Mode Power Supply (SMPS)
- **Connectivity**: Internal USB Hub
- **Structure**: PLA+ 3D-Printed Skeleton

## Software Stack
- **01 - Low-Level Control**: 60 FPS servo update loop, Ease() smoothing, blink state machine. (Completed)
- **02 - Mid-Level System**: Predefined emotion profiles, idle-life behaviors, serial command interpreter. (Completed)
- **03 - High-Level AI**: Speech recognition, LLM with RAG, emotional TTS (SoVITS), proactive curiosity system. (Future Add-On)

## Mechanical Design
Internal structures are crafted from durable PLA+ using 3D printing. The skeleton is designed to be lightweight while maintaining structural integrity. 21 servos are meticulously mounted and calibrated to provide full articulation capabilities.

## Electronics Design
A robust 5V 10A SMPS ensures stable power for all servo operations. The Seeed Studio XIAO acts as the brain, sending I2C signals to dual PCA9685 drivers, ensuring precise control over all 21 DOF.

## Control System
The control system translates high-level emotion commands into specific multi-axis servo trajectories. Expressions implemented include: happy, sad, angry, surprise, excited, sleepy, curious, and wink. The system also supports tongue/blep movements.

## Flowchart
TODO: Add detailed control flow diagram.

## Folder Structure
- /cad/ - 3D models and mechanical assets
- /docs/ - Project documentation and specifications
- /electronics/ - Schematics and PCB designs
- /firmware/ - Source code for Seeed Studio XIAO
- /hardware/ - Assembly instructions and BOM
- /images/ - Extracted images and diagrams
- /research/ - Research papers and references
- /simulation/ - Simulation models and scripts
- /videos/ - Demonstration videos
- /assets/ - UI/UX assets

## Installation
1. Clone the repository: git clone git@github.com:kaustubhgangurde/visage-robot-head.git
2. Navigate to the irmware/ directory and open the project in PlatformIO / Arduino IDE.
3. Install required libraries: Adafruit PWM Servo Driver Library.

## How to Build
1. 3D print all parts from the cad/ folder using PLA+.
2. Assemble the mechanical skeleton according to the hardware documentation.
3. Wire the electronics as per the schematics in electronics/.

## How to Run
1. Connect the Seeed Studio XIAO to your PC via USB.
2. Upload the firmware.
3. Send serial commands (e.g., "smile", "blink") to observe expressions.

## Future Scope
- **Mechanical**: Silicone skin molding for enhanced realism, enhanced eyebrow/cheek actuation.
- **AI & Software**: Stereo vision face tracking, sound-source localization, speech-to-speech AI, emotional TTS (SoVITS), RAG-based deployment.
- **Autonomy**: Proactive engagement system, long-term memory per user.

## Challenges
- Achieving smooth, biological-like motion without jerky transitions.
- Power distribution and managing high current spikes from 21 servos simultaneously.
- Miniaturizing the mechanical linkages within the spatial constraints of a human-sized head.

## Lessons Learned
- Implementing Ease() algorithms is crucial for removing robotic stiffness.
- Modular hierarchical control simplifies the management of complex animatronic systems.

## Gallery
![Mechanical Architecture](images/page_4_img_9.jpeg)
![Expression Demonstration](images/page_8_img_2.png)
![System Architecture](images/page_6_img_7.png)

## References
- Kaustubh Gangurde (12404266) - V.I.S.A.G.E. Presentation

## License
MIT License

## Author
**Kaustubh Gangurde** (12404266)

## Contact
TODO: Add contact information.


