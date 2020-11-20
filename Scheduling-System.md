The __Scheduling System__ is a management tool for running operations with the robot which allows execution complex tasks concurrently. It is provided as part of the `flashlib.core.scheduling` component.

## Introduction
Consider an _operating system_. Modern _operating systems_ contain a component for scheduling process execution. This component, which did not exist in initial _operating systems_, is what allows the _operating system_ to run multiple processes concurrently.

Similarly, we found that trying to manage tasks for multiple robot systems, which could actually run at the same time, is extremely difficult. This is exactly what the __Scheduling System__ offers robot developers.

## Getting Started

Robots who wish to use the scheduler, is required to use a systems-oriented code design, as described [here](https://github.com/Flash3388/FlashLib/wiki/Robot-Systems).

Once the robot is divided into systems, we can start implementing _actions_. _Actions_ are complex tasks, which support dependencies, execution steps, and are generally more powerful then simple `Runnable`s. _Actions_ take the form of `Action`. Due to their complex nature, it's best to read about them [here](https://github.com/Flash3388/FlashLib/wiki/Actions).

## Implementation

The _scheduler_ is described by the `Scheduler` interface with an implementation under `SingleThreadScheduler`.

Execution is normally synchronous to the robot main thread, and done in a batch. Basically, this means that thread-safety is unnecessary. In addition, this means that executing heavy tasks, such as IO operations is not recommended.

Being synchronous, the execution of the _scheduler_ is done iteratively, with a call to `Scheduler.run`. This call executes an iteration of _actions_. This is usually the responsibility of robot bases, and robot bases from __FlashLib__ mostly provide that, although it is best to refer to the documentation of the specific robot base to make sure. `RobotBase` itself does not run the __scheduler__, as it is not iterative.

