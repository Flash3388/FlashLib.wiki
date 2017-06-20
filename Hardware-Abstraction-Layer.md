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

The Hardware Abstraction Layer (HAL) is a method to allow simple use with multiple platforms. We aim to provide a general layer with easy interfacing and several platform specific implementations. Meaning that it is possible to create your own platform implementation to other platforms.

## Platforms

Since there are a lot of platforms available on the market, we will provide implementations for only several platforms.

### BeagleBone Black
![BBB](http://beagleboard.org/static/images/black_hardware_details.png)


Developed by BeagleBoard.org, BeagleBone Black is a cheap robotics platform. It has a 1 GHz ARM processor which runs a Linux-based OS, two 200 MHz Programmable Real-Time Units (PRUs), 512MB of DD3 RAM and 128 pin headers available with variying features, including: SPI, I2C, UART, ADC, etc.

What makes the BeagleBone Black such a great platform is its PRUs. While the main processor runs the main robot code, 
we can use the PRUs to perform real-time operations. Examples for such operations include real-time IO, real-time event responses, real-time calculations and more.

The Hardware Abstraction Layer relays heavily on the PRUs. An IO manager runs on a PRU and is responsible for handling IO with the hardware, while the main processor runs the logic using that IO data:

![BBB-HAL](https://i.imgur.com/P9FBY3e.png)

### Raspberry PI