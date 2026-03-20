A hub is a networking device used to connect multiple computers or devices within the same network. It can be considered a very simple form of a switch, as it forwards incoming data packets from one port to all other ports. Hubs operate at Layer 1 (Physical Layer) of the OSI model. Because this layer deals only with raw bit transmission, a hub cannot interpret or inspect the content of the data. It simply receives electrical signals (bits) and retransmits them without any filtering or decision-making.

A hub does not maintain any form of address table, meaning it has no knowledge of which device is connected to which port. As a result, all data is broadcast to every connected device. This leads to significant network congestion when multiple devices attempt to transmit data simultaneously.

In contrast, a switch operates at Layer 2 (Data Link Layer). It uses a MAC Address Table to intelligently forward frames only to the intended recipient. By reading MAC addresses, a switch ensures that data is delivered efficiently, unlike a hub which broadcasts everything to all devices.

From a physical perspective, all ports on a hub belong to the same collision domain. Hubs operate in half-duplex mode, meaning that devices can either send or receive data at a given time, but not both simultaneously. When multiple devices transmit at the same time, collisions occur, significantly degrading network performance.

Switches solve this problem by assigning each port to a separate collision domain and supporting full-duplex mode, allowing simultaneous sending and receiving of data without interference. This greatly improves network efficiency and performance.

Additionally, hubs are passive devices with no capability for error detection or loop prevention. Modern switches, on the other hand, implement advanced features such as Spanning Tree Protocol (STP) to prevent network loops and CRC (Cyclic Redundancy Check) for error detection. These capabilities ensure data integrity and maintain stability in larger network infrastructures.
