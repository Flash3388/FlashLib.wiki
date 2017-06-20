Organizing robot control can be extremely complicated. Most times we want a robot with several different control states.
Each state provides a certain control method for a specific situation. For example:
- Human operation (known as teleoperation): Controling the robot using joysticks and controllers.
- Autonomous operation: The robot is controlled by automatic algorithms which relay on sensors and time based operations.
- Etc.

## How does it work?

FlashLib provides a base control loop for multiple control modes. There are several basic control modes, but users can independently define custom modes:

![Robot Control](https://i.imgur.com/ot6dXYm.png)

Modes can be selected in many different ways, with strong possibllity for users defined selection processes. The selection proccess returns an identifier which is used to select the appropriate mode. An example for a selector is the control station, or the FRC driver station:

![DS](https://i.imgur.com/VbPlHcI.png)

As you can see, it provides 4 types of control modes:
- TeleOperated
- Autonomous
- Practice
- Test

That's in addition to the safety control mode: Disable