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