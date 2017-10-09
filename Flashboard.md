## Overview

Flashboard is a customizable multi-purpose dashboard for robot operations. Robot softwares can use it to display a multitude of data in different ways, as well as receive user input through it. In addition, robots can use Flashboard to perform image processing using FlashLib's Dynamic Vision System, and receive post-vision analysis.

### Flashboard Controls

To allow customization of data, Flashboard uses a dynamic control creation system. With it, users can define controls from the robot software and display them on Flashboard. Placement of the control on the flashboard depends on the control type.

There are 5 control types:
1. Simple Display: Simple display controls use text to display values. Those controls are read-only.
2. Graphic Display: Graphic display controls use different types of graphic controls to display data, for example: charts. Those controls are read-only.
3. Input Controls: Input controls allow changes of values from the robot or by user input to the dashboard.
4. Activation Controls: Activation controls can activate certain code parts in our robot once indicated by the dashboard.
5. Special Controls: Special controls use independent windows for display and input instead of the main window.

### Communications

Flashboard uses the FlashLib communications library for communication with the robot.
There are 2 communication types:
1. Standard: communication for flashboard controls data, using the `Communication` class.
2. Camera: communication for camera images for the camera display/vision operations, using the `CameraClient` class.

Both flashboard communication parts are "clients" and look for a remote server which should run on the robot. Each communication part can communicate with one remote at a time, but it is possible to split the remotes.

Standard communications can use either a TCP or a UDP protocol for communications, depending on user configuration.

### Vision

Flashboard uses FlashLib's vision library to perform image processing and then send the results to a connected robot. The vision itself is ran using a `VisionRunner` object, and is done in the following manner:
1. Image data is read from the Flashboard camera server. 
2. The vision runner analyzes the image using the selected `VisionProcessing` object.
3. The results are displayed on a post-processing frame mode.
4. The results are sent to the connected robot.

So for the vision to work, both the camera server and the standard communications must be connected and a `VisionProcessing` object must be selected.

When flashboard starts, it loads all vision XML files from `data/saves`. So you can place your file there for auto loading. It is possible to also manually load a vision file from the software.

On shutdown, flashboard saves any changes to vision parameters into the `data/saves` folder. This also means that if a file was loaded and is not in the saves folder, it will be saved there now.

### Flashboard Configuration

Flashboard has several parameters which can be configured by users and allow for customization in software operations.
Those parameters are saved in `data/dash.xml` and can be edited from there or from the software itself.

The currently avaliable properties used by flashboard are:
- vision.default: Name of a vision processing object to be set for use by default. must be in the saves folder `data/saves`. 
- host.robot: Hostname for the standard Flashboard communications to connect to. For example: roborio-3388-frc.local.
- host.cam: Hostname for the Flashboard camera communications to connect to. For example: roborio-3388-frc.local.
- comm.protocol: Communication protocol with the robot:
   - tcp: TCP protocol
   - udp: UDP protocol
- comm.port.local: Local port for standard robot communications. Default is 5800.
- comm.port.remote: Remote port for standard robot communications. Default is 5800.
- cam.port.local: Local port for camera robot communications. Default is 5802.
- cam.port.remote: Remote port for camera robot communications. Default is 5802.

If the configuration file is missing, it will be created with default settings. If values were changed in the file, but flashboard is currently running, those properties will not be updated and might be overriden when flashboard is closed.

## Remote Control

Remote control of the Flashboard is done using the `Flashboard` class in `edu.flash3388.flashlib.flashboard`. This class
allows users to add controls, control vision and send camera images.

### Communications

The robot control communication hosts the communication servers for standard and camera communications using the `Communications` class and `CameraServer` class. It is possible to only use one of the two and not both if wanted. It is also possible to set local ports and addresses if wanted instead of using defaults, but this would require making sure the
Flashboard software is configured accordingly.

### Initialization

Before using flashboard control, it is necessary to initialize it. This can be data by calling the `Flashboard.init()` method. It has 2 overloads:
- One receives a `Flashboard.FlashboardInitData` object which contains initialization data for flashboard
- Another simply receives initialization variables as parameters.

There are 5 initialization parameters:
- `mode`: mode indicates to the control class whether to initialize only standard communication, only camera communication or both. 
- `ipAddress`: the local ip address for the standard communications, or null to automatically detect. This is useful to insure that the currect local address is used in case of multiple network interfaces.
- `port`: local port for the standard communications.
- `camport`: local port for the camera communications.
- `tcp`: indicates whether the standard communications should use a TCP protocol or a UDP protocol for communications.

Once initialization is complete, users can start adding controls to the flashboard. If using standard communications, it is necessary to call `Flashboard.start()` to actuall start the standard communications.

### Controls

Each flashboard control is represented by a class which extends the `Sendable` class. Those can be attached to the Flashboard by calling `Flashboard.attach(Sendable)`. To use controls, make sure flashboard control was initialized for standard communication.

## User Interface

![Flashboard](https://i.imgur.com/dNnTZ8t.png)

1. Camera View: View control of images from the camera server.
2. Simple Display Controls: Area for simple controls which only display data. This includes: labels.
3. Graphic Display Controls: Area for graphic controls which only display data. This includes: charts and value indicators.
4. Input Controls: Area for controls which can receive input from users. This includes: input fields, sliders, combo boxes, check boxes.
5. Activation Controls: Area for controls which can perform activation. This includes: buttons.
6. Emergency Stop Control: Control for FlashLib's robot emergency stop mode.
7. Simple Vision Control Area: Simple control of Flashboard's vision runner, including:
   1. Processing selection
   2. Color Filter control
   3. Run control
8. Camera View Mode Sekectir: Vision view mode selector:
   1. Normal: Normal camera view
   2. Post Processing: Post vision analysis view. Shows analysis results.
   3. Threshold: Vision binary image.
9. Communication Indicator: Indicator for the standard flashboard communication connection.
10. Camera Server Indicator: Indicator for the flashboard camera server connection.
11. Toolbar:
    1. Vision: Controlling vision. 
       1. Load Parameters: Opens a loading window for vision parameters.
       2. Save Parameters: Opens a saving window for vision parameters.
       3. Show Vision Editor: Opens the Vision Editor Window.
    2. Monitoring: Tracking data from the robot.
       1. Show Logs: Opens the remote logs window. 
       2. Show PDP: Opens the PDP data tracking window.
       3. Show Motor Tester: Opens the motor data tracking window.
       4. Show PID Tuner: Opens the PID tuner window.
    3. Tools: Robot control tools.
       1. Show HID Control: Opens the HID control window.
       2. Show Mode Selector: Opens the operation mode selector window.
    4. Help: Utilities.
       1. Show Properties: Opens a properties editor and creator windows.
       2. Restart Communication: Restart both standard and camera server communication.

### Vision Control

The main window vision control allows for simple parameter control over the flashboard vision runner. Using it, users can stop/start the vision runner, select a processing object with which to perform image processing, and if the selected processing as a ColorFilter, it is possible to change its parameters.

### Vision Editor Window

![Vision Editor Window](http://i.imgur.com/nJvkxbm.png)

The Vision Editor window allows editing filters of a vision processing object loaded by Flashboard. This includes adding/removing filters, changing filters locations and changing values of their parameters.

### Log Window

![Log Window](http://i.imgur.com/PHwlGad.png)

The log window contains data for each log-type sendable. Data is received from the moment of attaching the SendableLog object to the Flashboard. Each different log has a tab of its own. FlashLib adds the default log as a SendableLog to Flashboard by default.

### Motor Tester Window

![Motor Tester Window](http://i.imgur.com/HC3NnHt.png)

The motor tester window can show data about motors, allowing operators to issure all motors operate as intended. 

There are 4 data display columns:
- Name: the name assigned to the motor for identification
- BrakeMode: indicates whether the motor is in brake mode or coast mode. True for brake mode, false for coast mode.
- Speed: indicates the current speed value of the motor. Usually the value is a Percent VBus data, that depends on what
the "get" method of the FlashSpeedController returns.
- Voltage: indicates the current voltage drop of the motor. Requires the existance of a voltage source.
- Current: indicates the current consumption of the motor. Requires the existance of a current source.

### PDP Window

![PDP Window](http://i.imgur.com/MbUpKxc.png)

The PDP window can show data from multiple Power Distribution Panels and is specific for FRC robots. It is necessary to select the PDP to show from the ComboBox. Once one is selected, data about it is shown. PDP data includes total current, voltage, tempature and current of each channel. Data is updated in real time. PDP 0 is loaded by default.

### PID Tuner Window

![PID Tuner Window](http://i.imgur.com/CMqGtlb.png)

The PID Tuner window allows users to track real-time PID control data. It shows a graph of the current process variable 
and allows changing the PID setpoint, P constant, I constant, D constant and F constant while running. In addition, it 
provides an ability to tune the PID feeds according to a desired tunning type. It is possible to create several PID tuners
on a robot and attach them to the Flashboard.

When using PID loops, it is recommanded to use the PID tuner provided to appropriatlly tune the loop for maximal performance.

### Properties Window

![Props Window](http://i.imgur.com/bSjeKRu.png)

There are two properties windows which allow to edit Flashboard properties:
- Edit Properties: Allows to edit the values of the existing properties.
- Create Properties: Allows to create new properties.

Those properties are saved under `data/dash.xml`.

### Emergency Stop

The emergency stop function allows disabling of robot functions in a press of a button. The specifics of such disabling differ between platforms, but all result in the same thing. When initialized, FlashLib automatically allows the Flashboard to use the emergency stop function.

## Controls

Flashboard contains an array of controls that are ready for use. Each control provides different functions. There are input controls, label controls and more.

## Labels

There are several types of labels which can be displayed on the flashboard. Each type allows for a different data type to be shown.

### BooleanProperty

A label for boolean data. Uses a boolean data source and automatically updates the data on the flashboard. Useful for indicating modes and boolean statuses. When the value is "false" the label is colored red, and when the value is "true" the text color is green. 

![StrProp](http://i.imgur.com/gq5xIxp.png)

### DoubleProperty

A label for double data. Uses a double data source and automatically updates the data on the flashboard. Useful for indicating sensor data.

![DProp](http://i.imgur.com/qhP2Sv6.png)

### StringProperty

A label for string data. Uses a string data source and automatically updates the data on the flashboard. Useful for indicating string-based modes and statuses.

![StrProp](http://i.imgur.com/dI176He.png)

## User Input

There are several different types of user inputs. Most provide input for similar data, but with a different input interface.

### DashboardButton

A button for executing Actions. When pressed, all attached Actions begin execution and the button is disabled. When all Actions finish execution, the button is enabled again.

![Btn](http://i.imgur.com/IUgzpTI.png)

### DashboardChooser

A combo box. Allows selection of a single option out of several. Useful for autonomous selection.

![Chooser](http://i.imgur.com/Y5vWiAH.png)

### DashboardCamViewSelector

A camera view selector for the Flashboard camera view. Presented as a combo box.

![CamView](http://i.imgur.com/rukWZld.png)

### DashboardInput

An input field for string, boolean or double values. Interfaces directly with the ConstantsHandler and allows only a single type of data. Updated from both the Flashboard and the robot, in case the value was changed. Useful for remote parameter setting.

![Input](http://i.imgur.com/v7QLwZ2.png)

### DashboardSlider

An input slider for double values. Limits the data between a specific range. Interfaces directly with the ConstantsHandler and allows only a single type of data. Updated from both the Flashboard and the robot, in case the value was changed. Useful for filters and limited parameters.

![Slider](http://i.imgur.com/sXl7KKM.png)

## Special Controls

Special controls cannot be classified as labels or input controls. They show data from specific sources. Some of those are shown in different windows.

### HIDSendable

Shows data from a controller or joystick. All built-in controller class already extend this Sendable and should be attached instead of creating a new instance. Data from axes and buttons are shown and updated in real-time.

![Hid](http://i.imgur.com/aGZtwKa.png)

### EmergencyStopControl

Control for the Emergency Stop function. Should not be created and attached manually, since it is automatically attached.

![Estop](http://i.imgur.com/1ZO03rm.png)

### SendableLog

Control for a log. Sends real-time log info. Logs are shown in a different window: LogWindow. The main FlashLib log is added automatically, as well as the power log.

![Log Window](http://i.imgur.com/PHwlGad.png)

### Tester and TesterMotor

The Tester is used to track motor data from the Flashboard. Each Tester can hold multiple motors which are wrapped in TesterMotor each. Each motor automatically shows speed data which is received from the speed controller's "get" method. If possible (the controller implements ModableMotor), data about brake mode is shown. To show additional data, it is required to attach a data source.

It is possible to use multiple Tester objects.

![Motor Tester Window](http://i.imgur.com/HC3NnHt.png)