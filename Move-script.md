# Explanation of the Move script

## Introduction
To make the UR-5 move to the desired position we use a _sendMove_ function. This is just a string of coordinates that will be sent to the UR-5 to make it move. See the [StateMachine.py](https://github.com/wouter291/LetsMoveIt-Pick-And-Place-UR5/blob/master/src/StateMachine.py) for the exact definition.

## Code
![sendMove](https://user-images.githubusercontent.com/52036531/60105070-f08ef280-9762-11e9-95d7-7870836f9cd2.png)

For every position the speed and acceleration can be adjusted for the optimal movement. The _sendMove_ function then sends the position, made with the [CopyPose](https://github.com/wouter291/LetsMoveIt-Pick-And-Place-UR5/blob/master/src/CopyPose.py) function, to the UR-5. 

We want feedback from the UR-5 to know when we've reached the position. To achieve this we've made a function called _waitForPosition_. This function sends feedback based on the robot's current speed.

![waitForPosition](https://user-images.githubusercontent.com/52036531/60105662-018c3380-9764-11e9-8a95-731a94e2cd72.png)
