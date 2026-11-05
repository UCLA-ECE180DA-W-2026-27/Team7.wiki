# Context

This article will explain how the Controller Area Network (CAN) protocol allows electronic control units (ECUs) found in vehicles and embedded systems to communicate reliably over a shared two-wire bus. It will cover the structure of a CAN frame, including identifiers, data fields, error-checking, and explain how it allows multiple nodes to share the bus without collisions. It will also explore the components and processes involved for CAN including differential signaling (CAN H+ and CAN L-), termination resistors, along with challenges involving noise immunity, and bus load. Finally, the article will examine how CAN can be implemented on microcontrollers and electronic control units to support uses like automotive diagnostics, sensor networking, and real-time control systems.

## Controller Area Network (CAN): How Vehicles and Microcontrollers Talk to Each Other
## Introduction

A modern car can have well over 100 electronic control units (ECUs) that manage critical components like the engine, brakes, and airbags. Wiring every one of these units directly to each other would not only take a lot of cable, but is not cost effective. To solve this, in the 1980s Bosch developed the Controller Area Network (CAN). CAN is a serial communication protocol that allows multiple devices to share the same 2 wires and still communicate reliably. Decades later CAN is now industry standard used in vehicles, industrial machinery, and robotics.

## The Physical Layer

CAN sends data over a twisted pair of wires referred to as the CAN High (CANH) and CAN Low (CANL) wires. Information is carried in the voltage difference between the two lines instead of the voltage on either one. Since noise usually affects both wires equally, a twisted pair cancels the noise out, allowing our voltage difference to remain consistent. This is also why CAN works well in noisy places like in an engine bay.

The bus has two logical states, 0 and 1 referred to as dominant and recessive. A dominant bit (logical 0) is sent when a transceiver uses CANH high and CANL low and a voltage difference is registered. A recessive bit (logical 1) is what the bus returns to when no one is driving it, meaning both wires sit at about the same voltage. 

In CAN networks we have a 120 Ω termination resistor placed at each end of the bus used to stop signal reflections in the system. Common bit rates for CAN are 125 kbps, 250 kbps, 500 kbps, and 1 Mbps, and bit rates are selected to limit a tradeoff between speed and cable length. A 1 Mbps network is limited to around 40 meters, while slower rates can reach several hundred meters.

## CAN Frames Explained

<img width="2000" height="300" alt="image" src="https://github.com/user-attachments/assets/4c70f3cc-00d0-458f-84a6-90f5ef0e9125" />




CAN is message-based, which means the nodes on the bus don’t have addresses. Instead, every message carries an identifier that says what the message is about, such as engine speed, and each node has the freedom to decide for itself which topics it wants to receive.

A standard data frame is sent in a fixed order. It begins with a single dominant (logic 0) bit that signals the start of a message. Next comes the identifier, which is 11 bits long in a standard frame or 29 bits in an extended frame. The identifier also sets the message’s priority, so when two different nodes talk at the same time, the more important message wins. After that is the control field, which includes the data length code that tells receiving nodes how many bytes of data to expect. The data field follows spanning 0 to 8 bytes. Next we have a 15-bit ‘cyclic redundancy check’, which receiving nodes use to detect corrupted messages. Lastly the receiving node acknowledges the message was received with a dominant bit . The frame finishes with a run of recessive bits called the end of frame.

To keep all receiving nodes synchronized, CAN uses bit stuffing. After five identical bits in a row, the transmitter inserts one extra bit of the opposite value, and the receivers remove it and use it as a signal edge to resynchronize on. So if a transmitter was trying to send 00000 it would be sent as 000001, and the receiver drops the final 1 to recover the original data.

## Sharing the Bus Without Collisions

When a transmitting node sends its identifier, it also reads the bus. If it sends a recessive bit but reads a dominant bit, it knows another node is sending a higher priority message, so it stops transmitting and tries again later. The message with the lower identifier value continues without any delay or corruption. This makes CAN a good fit for real-time control, because important messages like braking can be given the lowest identifiers and therefore the highest priority.

## Applications

CAN’s reliability and low cost have made it standard in many industrial fields. In vehicles, the diagnostic port uses CAN so that technicians can read fault codes and live sensor data. CAN is also widely used for sensor networking in automation, robotics, and agricultural equipment, where several controllers spread out across a machine need to share data quickly and reliably. CAN combines differential signaling, priority-based arbitration, and error handling, which is why it has stayed relevant for almost four decades.
