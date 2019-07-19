# Welcome to the FlashLib wiki!
In this wiki we will be reviewing the FlashLib library - its features and functionalities, advanteges and disadvanteges;  and learn about robot development.

- [Introduction](#introduction)
- [Features](#features)
- [Getting Started](#getting-started)
- [Building](#building)

## Introduction
FlashLib is a robotics software development library for Java and C++. It provides various tools and features for developers, making the creation of robotics solutions much easier. 

Initially, FlashLib was developed specifically for use in the FIRST Robotics Competition (FRC), but over time it has grown and can now provide the same services for non-FRC robots. 

FlashLib is an open-source library. Our main aim for the library is community development, and as such, we welcome anyone who wants to contribute. We have several guidelines for contibution, which were placed to avoid misunderstandings or some other issues. The guidlines are specified in [CONTRIBUTING.md](https://github.com/Flash3388/FlashLib/blob/master/CONTRIBUTING.md). In addition, we use a [BSD license](https://opensource.org/licenses/BSD-3-Clause) and hence FlashLib is free for both academic and commercial use. 

## Features

FlashLib provides a lot of features for users, some can even be used for non-robot projects.

### Robot Framework

The robot framework provides a base for running and controlling robots and managing operations on the robot with ease. In addition to that, users have access to control loops, algorithms and more, all of which is completely optional. So basically, it is possible to immediately jump into creating a software without worrying about planning the robot control.

#### Robot Control

__FlashLib__ uses a control loop for robot control. Users define control modes for their robot and the framework runs a continuous loop which execute user code for the appropriate operation mode when necessary. Selecting operation modes depends on users, because there are many ways choose modes. So it is possible to set the mode from the robot, or an entirely different and remote software.

#### Task Scheduling

Most robots have multiple systems, each performing a different task at the same time, and controlling that from code can sometimes get messy. Because of that, __FlashLib__ introduces a scheduling system which allows users to execute and schedule tasks for multiple robot systems quickly. Using the scheduling system allows for quick execution of a dozen different tasks, something that can be incredibly useful with autonomous robots.

Please refer to the [Robot Scheduling System](https://github.com/Flash3388/FlashLib/wiki/Robot-Scheduling-System) page for further information.

#### Human Interface Devices 

Sometimes manual control is wanted for the robot, and this too, is already taken care of. __FlashLib__ provides an HID package, filled with different types of controls and execution tasking. The actual retrieval of HID data is abstracted, so users can read data from controllers however they like.

#### Sensors

Like actuators, many sensors exist, so __FlashLib__ integrates sensors using abstract control. That way, any sensor can be used alongside __FlashLib__. In addition, several sensors are already implemented in __FlashLib__.

#### Control Algorithms

__FlashLib__ features several awesome control algorithms which provide control of popular drive systems, such as: tank drive, mecanum drive, etc; as well as autonomous motion algorithms for sensor-based operation. 

#### PID

__FlashLib__ provides a build-in _PID_ controller, allowing users to control the robot's operation more reliably. The controller itself is used in __FlashLib__'s motion algorithms extensively.

### Vision Library

Image processing is awesome. It copies the power of the human eyesight and allows our robot to collect more data from its surroundings. But, for all its merits, it is extremely difficult to code. So __FlashLib__ introduces the Dynamic Vision System which makes image processing a lot easier to execute and control.

You can read [this](https://github.com/Flash3388/FlashLib/wiki/Dynamic-Vision-System) wiki page for more information.

## Getting Started

To start developing robot software using __FlashLib__, please refer to [here](https://github.com/Flash3388/FlashLib/wiki/Robot-Development-w--FlashLib#flashlib-features).

For __FlashLib__ usage in _FRC_ robots, read [this](https://github.com/Flash3388/FlashLib/wiki/FlashLib-in-FRC) page.

## Building

__FlashLib__ uses version `4.9` of the Gradle build tool for building. It is recommended to use the _gradle_-wrapper provided with the project. Use `gradlew.bat` in windows and `./gradlew` in linux.

To build all of __FlashLib__, simply run `gradlew.bat build` (on _Windows_ platforms) or `./gradlew build` (on _Linux_ platform) in the root directory of the project. But, it is possible to build only parts of the library depending on which is wanted.