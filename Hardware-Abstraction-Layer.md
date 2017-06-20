The FlashLib Hardware Abstraction Layer provides abstract control of IO for several platforms, thus allowing easy development for multiple robotic platforms. Current platforms in development are BeagleBone Black and Raspberry PI.

## How does it work?
When it comes to robot control, there are several layers:

![HAL](https://i.imgur.com/wqSXVRm.png)

- Control Layer: The highest layer, where most user code is written. This layer consists of device usage,
motion algorithms, control loops, etc.
- Device Layer: Provides interfacing with electronic devices: Motor Controllers, Sensors, etc. User code can be written here as well, but usually it's not neccessary.
- Hardware Layer: Made out of 2 parts, this is the lowest layer. It provides electronic interfacing and IO.
  - Interface: The interface part provides an abstract code for IO usage. This part is merely abstract and does not directly interface with hardware. Since it is abstract, this code can be used for multiple platforms without a problem.
  - Control: The control part is resposible for directly accessing the hardware on the platform. Each platform needs a seperate implementation of this part, since the hardware is different.