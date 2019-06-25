# Communication between the UR-5 and the docking-station

## Introduction
The communication between the UR-5 and the docking-station is established via communication between the available IO's.

## Code

We used the code for the communication in the [StateMachine.py](https://github.com/wouter291/LetsMoveIt-Pick-And-Place-UR5/blob/master/src/StateMachine.py) file. From the [io_interface.py](https://github.com/wouter291/LetsMoveIt-Pick-And-Place-UR5/blob/master/src/io_interface.py) file we import the _set_digital_out, set_states_ and _callback_ function. To be able to communicate between the IO's we've set up a subscriber with callback.

![IO Subscriber](https://github.com/wouter291/LetsMoveIt-Pick-And-Place-UR5/issues/1#issue-460379007)