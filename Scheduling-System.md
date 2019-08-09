The __Scheduling System__ is a management tool for running operations with the robot which allows execution complex tasks concurrently. 

## Introduction
Consider an _operating system_. Modern _operating systems_ contain a component for scheduling process execution. This component, which did not exist in initial _operating systems_, is what allows the _operating system_ to run multiple processes concurrently.

Similarly, we found that trying to manage tasks for multiple robot systems, which could actually run at the same, is extremely difficult. This is exactly what the __Scheduling System__ offers robot developers.

## API
The _scheduler_ is implemented in the `Scheduler` class.

## Execution 
The _scheduler_ can execute _tasks_ and _actions_. _Tasks_ are simple operations, which can be executed once, or repeatedly. _Actions_ are complex tasks, which support dependencies, execution steps, and are generally more powerful.

Execution is synchronous to the robot main thread, and done in a batch. Basically, this means that thread-safety is largely unnecessary. In addition, this means the executing heavy tasks, such as IO operations is not recommended.

Being synchronous, the execution of the _scheduler_ is done iteratively, with a call to `run`. This call executes an iteration of _tasks_ and _actions_. This is usually the responsibility of robot bases, and robot bases from __FlashLib__ mostly provide that, although it is best to refer to the documentation of the specific robot base to make sure. `RobotBase` itself does not run the __scheduler__, as it is not iterative.

### Execution Modes
The _scheduler_ supports several execution modes:
- `ALL`: execute both _tasks_ and _actions_
- `ACTIONS_ONLY`: execute only _actions_
- `TASKS_ONLY`: execute only _tasks_
- `NOTHING`: don't execute anything

### Executing Tasks
_Tasks_ take the form of `SchedulerTask`. This interface has a single method `run`, which returns `true` to continue running, or `false` to stop running. Each iteration of the _scheduler_ invokes `run`.

To add a task for execution, call `Scheduler.add`. You may remove a task by calling `Scheduler.remove`. Due to the synchronous nature of the _scheduler_, a new _task_ will only start when the _scheduler_ has performed it's iteration, but removal is immediate.

Use the `Tasks` class for helper methods for creating tasks. 

### Executing Actions
_Actions_ take the form of `Action`. Due to their complex nature, it's best to read about them [here](https://github.com/Flash3388/FlashLib/wiki/Actions).

When an _action_ is started, there might be a case where 2 _actions_ require the same requirements. This is known as a conflict. The _scheduler_ takes responsibility for resolving such conflicts by canceling the execution of running _actions_ which cause the conflicts, preferring to keep the new ones.