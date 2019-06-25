# Communication between the UR-5 and the docking-station

## Introduction
The communication between the UR-5 and the docking-station is established via communication between I/O's.

## Code

We used the code for the communication in the [StateMachine.py](https://github.com/wouter291/LetsMoveIt-Pick-And-Place-UR5/blob/master/src/StateMachine.py) file. From the [io_interface.py](https://github.com/wouter291/LetsMoveIt-Pick-And-Place-UR5/blob/master/src/io_interface.py) file we import the _set_digital_out, set_states_ and _callback_ function. To be able to communicate between the I/O's we've set up a subscriber with callback.

![I/O subscriber](https://user-images.githubusercontent.com/52036531/60097457-bbc76f00-9753-11e9-89fd-a7b79d00d4af.png)

We then define the callback function to be able to set the different in en outputs to high or low.

![Callback](https://user-images.githubusercontent.com/52036531/60097884-a737a680-9754-11e9-9c29-b635340138d2.png)

The script then waits until it gets a high input from the docking station and then begins to move. When the UR-5 arm has picked up the container, it sends a high output signal so that the docking station goes back down again to pick up a new container.

![Setting the IOs](https://user-images.githubusercontent.com/52036531/60100876-f4b71200-975a-11e9-9451-716a49be0fad.png)

