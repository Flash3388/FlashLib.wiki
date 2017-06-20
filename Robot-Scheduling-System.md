The Robot Scheduling System acts like a small operating system and allows easy control of multiple systems at the same time. Each system on the robot is represented by a System object and can run a single Action at each given time. Those Actions are managed and scheduled by the Scheduler, which is also resposible of making sure to avoid collision between multiple Actions on a single System. When an Action is started, the Scheduler checks if the System already has an Action running on it, and cancels that Action. It is possible to define a default Action for each System. If no Action is running on that System and a default Action exists, that Action will be executed.

## How to Use?

![Scheduling System](http://imgur.com/w3bhShz)
