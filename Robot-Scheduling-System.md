The Robot Scheduling System acts like a small operating system and allows easy control of multiple systems at the same time. Each system on the robot is represented by a System object and can run a single Action at each given time. Those Actions are managed and scheduled by the Scheduler, which is also resposible of making sure to avoid collision between multiple Actions on a single System. When an Action is started, the Scheduler checks if the System already has an Action running on it, and cancels that Action. It is possible to define a default Action for each System. If no Action is running on that System and a default Action exists, that Action will be executed.

## How does it work?

The scheduling system bases its operation on dividing the robot into different systems, each represented in a different class and provides logic for actuator control and sensor input:
![Robot Systems](http://i.imgur.com/7cdWonv.png)

Each System can have one Action running on it at any given time. That Action is resposible for executing programmed control algorithms for that System. The Actions are executed by the Scheduler:
![Scheduling System](https://i.imgur.com/Dq3qRNI.png)

The Scheduler's main job is to execute Actions. When an Action is started, it is registred into the Scheduler. The Scheduler checks if the System it uses has another Action in execution, and if it does that Action is interrupted. Regardless, the new Action starts running.

For safety reasons, the Scheduler can be easily disabled. When the robot enters Disabled mode in the control loop, the Scheduler is disabled as well and all Actions are removed, preventing execution of algorithms on Systems.

## Wrapping Actions

Sometimes we find ourselves in a situation where we want to use a single Action in multiple scenerios, each time with different settings. For example: We have a firing Action which is used to fire a cannon. We want to used that Action to fire continuosly during operator control, but we also want the same Action to be used during automatic control with a timeout. Such cases might force us to recrate the same Actions but with different settings.

To avoid such issues, FlashLib introduces the concept of Action wrapping. 

The idea is that each Action can be wrapped inside an Action wrapper which adds specific settings to the execution of that action, but those settings remain only within the wrapper. Meaning that the wrapper will execute the Action with new settings, but if the Action is executed without the wrapper those settings will not exist.

![Wrapping](http://i.imgur.com/x1G97K2.png)

So let's say we have a "move" Action which rotates a motor. It is possible to wrap it to execute with a timeout, let's call that Action "timed move". It is also possible to wrap it to execute for a System - "system move". When we run "move", the Action will execute normally. When we run "timed move" the Action will execute like "move" but will stop when a timeout was reached. And when we run "system move", the Action will execute like "move" but will have a System requirement.

Basically, wrapping Actions gives us the ability to use a base Action with many different settings without needing to worry about changing the base, because only copies are used.

The following wrappers are available:
- TimedAction: Executes an Action with a timeout.
- SystemAction: Executes an Action with a System requirement.

## Specialized Actions

There are a number of Actions which provide special functionalities that can be extremely useful in different cases:
- InstantAction: An Action which executes only once.
- ActionGroup: Executes several Actions in a sequence or in parallel.
- ConditionalAction: Executes one of 2 Actions depending on the status of a boolean source. 
- SelectableAction: Executes a single Action out of a collection of Actions depending on the value of an integer source.
- RunnableAction: Executes a given Runnable object continuously.
- InstantRunnableAction: Executes a given Runnable object once.
- CombinedAction: Executes a number of Actions at the same time, continuously, until all are finished. Provides a base for complicated algorithms which combine multiple Actions.
- SourceAction: A standard Action which provides a double source for post execution data reading. This type is used mostly for CombinedAction since the data source allows the main algorithm to read data about the motion requirement.
