# Controller Area Network (CAN): How Vehicles and Microcontrollers Talk to Each Other

## Introduction

A modern car can have well over 100 electronic control units (ECUs) that manage critical components like the engine, brakes, and airbags. Wiring every one of these units directly to each other would not only take a lot of cable, but would also not be cost-effective. To solve this, in the 1980s Bosch developed the Controller Area Network (CAN), which was publicly introduced in 1986 [1]. CAN is a serial communication protocol that allows multiple devices to share the same two wires and still communicate reliably. Decades later, CAN is now an industry standard used in vehicles, industrial machinery, and robotics.

This article will explain how the CAN protocol allows electronic control units and microcontrollers to communicate reliably over a shared two-wire bus. It will cover the structure of a CAN frame, including identifiers, data fields, error checking, and how multiple nodes can share the bus without corrupting each other's messages. It will also explore differential signaling, termination resistors, and challenges involving noise immunity and bus load. Finally, the article will examine how Classical CAN can be implemented on microcontrollers to support applications like automotive diagnostics, sensor networking, and real-time control systems.

## The Physical Layer

CAN sends data over a twisted pair of wires referred to as the CAN High (CANH) and CAN Low (CANL) wires. Information is carried in the voltage difference between the two lines instead of the voltage on either one. Since electrical noise often affects both wires similarly, using a twisted pair and differential signaling helps cancel out common-mode noise, allowing the voltage difference to remain consistent. This is also why CAN works well in noisy places like an engine bay [2].

The bus has two logical states, 0 and 1, referred to as dominant and recessive. A dominant bit (logical 0) is sent when a transceiver drives CANH high and CANL low, and a voltage difference is registered. A recessive bit (logical 1) is what the bus returns to when no node is driving it, meaning both wires sit at about the same voltage.

As shown in Fig. 1, during a typical recessive state, CANH and CANL both sit at approximately 2.5 V, resulting in a voltage difference of approximately 0 V. During a dominant state, CANH rises to approximately 3.5 V, while CANL drops to approximately 1.5 V, resulting in a voltage difference of approximately 2 V [2].

<img width="800" height="344" alt="image" src="https://github.com/user-attachments/assets/a3dff2ab-f630-4685-b0d8-d68f8bff93f5" />

*Fig. 1. Typical CANH and CANL voltages during dominant and recessive states. Illustration based on [2].*


In high-speed CAN networks, a 120 Ω termination resistor is placed across CANH and CANL at each end of the bus to minimize signal reflections in the system. Common bit rates for CAN are 125 kbps, 250 kbps, 500 kbps, and 1 Mbps. Bit rates are selected based on the tradeoff between communication speed and cable length. A 1 Mbps network is typically limited to around 40 meters, while slower rates can reach several hundred meters [2], [3].

## CAN Frames Explained

CAN is message-based, which means the CAN protocol itself does not assign addresses to individual nodes. Instead, every message carries an identifier that says what the message is about, such as engine speed, and each node can decide which messages it wants to receive.

<img width="1000" height="232" alt="image" src="https://github.com/user-attachments/assets/d815579a-f1ec-417f-89c9-2423bb7fa459" />

*Fig. 2. Structure of a standard Classical CAN data frame with an 11-bit identifier. Illustration based on [2] and [4].*


A CAN data frame is sent in a fixed order, as shown in Fig. 2. It begins with a single dominant (logic 0) bit that signals the start of a message. Next comes the arbitration field, which includes the identifier. The identifier is 11 bits long in a standard frame or 29 bits in an extended frame. The identifier also sets the message's priority, so when two different nodes talk at the same time, the higher-priority message wins.

After that is the control field, which includes the data length code (DLC) that tells receiving nodes how many bytes of data to expect. The data field follows, spanning 0 to 8 bytes, or 0 to 64 bits, as shown in Fig. 2.

Next is a 15-bit cyclic redundancy check (CRC) sequence, which receiving nodes use to detect corrupted messages. Although Fig. 2 shows a 16-bit CRC field, this is because the field also includes a single recessive bit called the CRC delimiter.

Lastly, at least one receiving node acknowledges that the message was received correctly by transmitting a dominant bit in the acknowledgment (ACK) slot. The frame finishes with seven recessive bits called the end of frame (EOF) [4].

To keep all receiving nodes synchronized, CAN uses bit stuffing. After five identical bits in a row within certain fields of the frame, the transmitter inserts one extra bit of the opposite value, and the receivers remove it and use the resulting signal edge to resynchronize. So if a transmitter was trying to send 00000, it would be sent as 000001, and the receiver drops the final 1 to recover the original data [4].

## Sharing the Bus Without Collisions

When a transmitting node sends its identifier, it also reads the bus. If it sends a recessive bit but reads a dominant bit during arbitration, it knows another node is sending a higher-priority message, so it stops transmitting and tries again later. When comparing two standard CAN frames with different identifiers, the message with the lower identifier value continues without being interrupted or corrupted by arbitration.

This makes CAN a good fit for real-time control because important messages like braking can be assigned lower identifiers and therefore higher priority [4].

For example, Fig. 3 shows two nodes attempting to transmit messages with identifiers of 0x100 and 0x300. When the two identifiers reach their first differing bit, the node with identifier 0x100 sends a dominant bit, while the node with identifier 0x300 sends a recessive bit. Since a dominant bit overrides a recessive bit, the node with identifier 0x300 stops transmitting and waits for the bus to become available again.

<img width="900" height="307" alt="image" src="https://github.com/user-attachments/assets/481d602d-83dc-4201-be01-47b8767f3340" />

*Fig. 3. Arbitration between two CAN nodes with identifiers 0x100 and 0x300. Illustration based on the arbitration process described in [4].*


## Error Detection and Handling

Another reason CAN is able to communicate reliably is its ability to detect and respond to errors. CAN uses several methods of error detection, including CRC checks, bit monitoring, bit stuffing checks, frame format checks, and acknowledgment checks.

For example, if electrical noise causes a bit within a message to change, the receiving node may calculate a different CRC value from the one included in the transmitted frame. This allows the receiving node to recognize that the message has been corrupted. An error-active node can then transmit an error flag, causing the corrupted message to be discarded. The original transmitter will normally attempt to send the message again once the bus becomes available.

CAN also uses transmit and receive error counters to keep track of how frequently a node encounters errors. If a node continues to experience errors, it can enter an error-passive state, limiting its ability to disrupt communication. If its transmit error counter continues to increase beyond the permitted limit, it enters a bus-off state and can no longer participate in communication until it recovers. This helps prevent a faulty node from continuously interfering with the rest of the network [4].

## Challenges and Limitations

Although CAN is designed to operate in electrically noisy environments, it is not completely immune to interference. Improper termination, long wire branches, poor grounding, and large amounts of electromagnetic interference can still cause errors in communication. Using twisted-pair wiring, proper termination, and short connections between individual nodes and the main bus helps improve the reliability of the system.

Another challenge involving CAN is bus load, which refers to the percentage of time the bus is occupied by messages. Since all nodes share the same two wires, only one successful message can be transmitted at a time. If too many nodes are attempting to transmit frequently, lower-priority messages may experience longer delays as higher-priority messages continue to win arbitration.

For example, on a 500 kbps CAN network, if transmitted frames collectively occupy 350,000 bit periods per second, the bus load is approximately 70%. This leaves less available time for additional messages and retransmissions.

To reduce these issues, engineers must select appropriate bit rates, assign identifiers based on the importance of each message, and control how frequently each node transmits information [5].

## Implementing CAN on Microcontrollers

To implement CAN on a microcontroller, two main components are needed: a CAN controller and a CAN transceiver. The CAN controller is responsible for creating and receiving CAN frames, handling arbitration, and performing error detection. The CAN transceiver is responsible for converting the microcontroller's digital signals into the differential signals carried by CANH and CANL.

Some microcontrollers, such as the ESP32, already have a built-in CAN-compatible controller called the Two-Wire Automotive Interface (TWAI). However, an external CAN transceiver is still needed to connect the microcontroller to the physical bus [6].

For example, two ESP32 microcontrollers can communicate using two SN65HVD230 CAN transceivers. Each ESP32's configured transmit and receive pins would connect to the corresponding digital input and output pins on its transceiver. Both transceivers would be supplied with 3.3 V and share a ground reference. The CANH and CANL pins of the transceivers would then be connected together, with a 120 Ω resistor placed across the two lines at each end of the bus [7].

Both microcontrollers would be configured to operate at the same bit rate, such as 500 kbps. One microcontroller could then read a temperature sensor and transmit its measurements using a message identifier of 0x200. The other microcontroller could receive that message and display the temperature or use the information to control another device.

This allows multiple microcontrollers and sensors to communicate over the same two wires without requiring separate communication lines between every device.

## Applications

CAN's reliability and low cost have made it standard in many industrial fields. In vehicles, the diagnostic port uses CAN so that technicians can read fault codes and live sensor data. CAN is also widely used for sensor networking in automation, robotics, and agricultural equipment, where several controllers spread out across a machine need to share data quickly and reliably.

An example of how CAN can be used in a vehicle is when a driver presses the brake pedal. A brake control ECU can read information from a brake pedal sensor and transmit a CAN message containing information such as whether the brake pedal has been pressed and how far it has been pressed.

In a simplified example, this message could have an 11-bit identifier of 0x100 and a data length of two bytes. The first byte could indicate whether the brake pedal is pressed, while the second byte could represent the pedal position as a percentage. Other ECUs, such as the powertrain controller, could receive this information and respond accordingly.

If another ECU attempts to transmit less urgent information, such as cabin temperature, using an identifier of 0x300 at the same time, the braking message would win arbitration because it has a lower identifier value. This allows important information to be prioritized without corrupting either message. The actual identifiers and data formats would depend on the vehicle manufacturer's implementation.

## Conclusion

CAN combines differential signaling, priority-based arbitration, and error handling, which is why it has stayed relevant for four decades. Differential signaling allows CAN to operate reliably in electrically noisy environments, while arbitration allows multiple nodes to share the same bus and prioritize important messages. Error detection and fault confinement help prevent corrupted messages and faulty nodes from disrupting communication.

When implementing CAN, engineers must consider factors such as cable length, termination, bit rate, bus load, and message priority. By properly accounting for these factors, CAN provides a reliable and cost-effective way for electronic control units, microcontrollers, and sensors to communicate in vehicles and other embedded systems.

## References

[1] CAN in Automation, “History of CAN technology.” [Online]. Available: https://www.can-cia.org/can-knowledge/history-of-can-technology

[2] S. Corrigan, “Introduction to the Controller Area Network (CAN),” Texas Instruments, Application Report SLOA101B, May 2016. [Online]. Available: https://www.ti.com/lit/an/sloa101b/sloa101b.pdf

[3] Analog Devices, “Controller Area Network (CAN) Implementation Guide,” Application Note AN-1123. [Online]. Available: https://www.analog.com/en/resources/app-notes/an-1123.html

[4] Robert Bosch GmbH, “CAN Specification, Version 2.0,” Sept. 1991. [Online]. Available: https://esd.cs.ucr.edu/webres/can20.pdf

[5] CAN in Automation, “Designing a CAN network.” [Online]. Available: https://www.can-cia.org/can-knowledge/designing-a-can-network

[6] Espressif Systems, “Two-Wire Automotive Interface (TWAI),” ESP-IDF Programming Guide. [Online]. Available: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/twai.html

[7] Texas Instruments, “SN65HVD23x 3.3-V CAN Bus Transceivers,” Datasheet. [Online]. Available: https://www.ti.com/lit/ds/symlink/sn65hvd230.pdf
