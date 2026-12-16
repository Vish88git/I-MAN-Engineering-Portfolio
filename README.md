# I-MAN-Engineering-Portfolio
I-MAN — Indoor Mapping & Autonomous Navigation
I-MAN (Indoor Mapping & Autonomous Navigation), formerly CatCar, is an independent robotics and systems engineering project focused on developing an intelligent four-wheel-drive platform for indoor mapping, environmental perception and autonomous navigation.

The project began as an ESP32-controlled mobile robot with wireless operation, motor control, sensor integration and a fully functional over-the-air (OTA) firmware update pipeline. It has since evolved into a multidisciplinary platform encompassing mechanical engineering, electronics, embedded systems, robotics software and connected device diagnostics.

Mechanical Engineering: The platform features a modular mechanical architecture designed using CATIA, supported by structural CAE in PrePoMax, including gravity and braking load cases. Development includes design for manufacturing, PETG/FDM 3D printing, component sourcing, supplier evaluation, cost optimisation and assembly planning.

Electronics and Embedded Systems: A custom four-layer signal PCB was designed using KiCad, incorporating embedded controller interfaces, sensor connectivity, power distribution interfaces, grounding and EMI considerations. ESP32-based motor control, encoder feedback and OTA firmware deployment provide a foundation for iterative firmware development and testing.

Perception and Edge Computing: Raspberry Pi 5 running ARM64 Linux serves as the onboard computing platform for perception and robotics software. The system incorporates 2D LiDAR, an RGB-D depth camera, IMU and distance sensors, with ROS2, Python and Docker supporting data acquisition, processing and integration.

Connectivity and Diagnostics: Real-time telemetry and remote visualisation through Foxglove enable monitoring of sensor streams, communication performance and system behaviour. SSH, Wi-Fi, WebSocket communication, diagnostic logs and bandwidth optimisation support remote troubleshooting and connected system development.

Product Ownership: I-MAN demonstrates end-to-end product development, including requirements definition, architecture decisions, roadmap planning, BOM management, supplier coordination, technical trade-offs, cost control and staged validation. The V1 scope prioritises a reliable skid-steer platform, while future iterations will explore enhanced motion capabilities and deeper hardware integration.

Current Progress: Mechanical design, component manufacturing, PCB design, OTA firmware testing and perception subsystem integration have been achieved. Final mechanical and electrical assembly, integrated system validation, SLAM and autonomous navigation capabilities are under development.

I-MAN represents an exploration of the intersection between physical engineering and software-defined intelligent systems, bringing together the disciplines required to transform an engineering concept into a functional connected robotic product.
