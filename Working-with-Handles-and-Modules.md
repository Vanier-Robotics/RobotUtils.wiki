A robot wouldn't be able to do anything if it can't act upon its environment using motors or LEDs. However, when robot system become more and more complex, we might have two parts of the code that want to use an actuator in different ways. RobotUtils solves this problem with Handles. They are similar to thread locks if you have ever used those. Essentially, when a first source uses it, it will enter a *used* state, preventing any other source from accessing it until it is released again. This can also allow for the optimization of some sensors that require a certain delay to get data. We can update the value once per update instead of causing a delay every time a different part of the program requires it. A `HandleManager` object keeps track of all the current handles and resets all of them after each update. Finally, `Module`s use one or more of these Handles and make sure the latter are used properly.

# Creating our `Handle`s
Let's start by creating handles for the four motors of our drivetrain, as well as a `HandleManager`:
```cpp
rou::PwmHandle frontLeftMotor(CRC_PWM_12);
rou::PwmHandle frontRightMotor(CRC_PWM_11);
rou::PwmHandle backRightMotor(CRC_PWM_10);
rou::PwmHandle backLeftMotor(CRC_PWM_9);

rou::HandleManager handleManager;
```
This code can go anywhere before you create your mode objects and after the `#include` directives. We have to indicate to RobotUtils which pins our motors are bound to, but that's it. There are more parameters available when creating a `PwmHandle` and you can have a look at them [here](https://vanier-robotics.github.io/docs/robot-utils/classrou_1_1_pwm_handle.html). There are also other types of Handles (both input and output), which are listed [here](https://vanier-robotics.github.io/docs/robot-utils/hierarchy.html). The handle manager doesn't need any parameters here, but we will need to add our handles to it in the `setup()` function:
```cpp
    handleManager.addHandle(&frontLeftMotor);
    handleManager.addHandle(&frontRightMotor);
    handleManager.addHandle(&backRightMotor);
    handleManager.addHandle(&backLeftMotor);

    modeManager.changeMode(&idleMode);
```
The `HandleManager` will automatically set-up the pins for our different handles (if needed), so we do not need to worry about it ourselves! This also means that we have to be careful that no two Handles refer to the same pin. Also note that we pass in pointers to our handles to the `HandleManager`. We now need to release all of our `Handle`s before we update our modes in the `loop()` function:
```cpp
    handleManager.releaseAll();

    modeManager.update(dt);
```
This ensure that our handles can be used again in the next update. Now, to get our robot moving, we will need to create a `Module` object.

# Using a `Module` to move the robot
Modules use handles to perform certain actions, ranging from turning on an LED to moving a full drivertrain in a specific style. Going back to the `HolonomicMode` from the previous tutorial, we will need to add a few private member variables and a constructor:
```cpp
class HolonomicMode : public rou::Mode
{
public:
    HolonomicMode(rou::PwmHandle* frontLeftMotor, rou::PwmHandle* frontRightMotor,
        rou::PwmHandle* backRightMotor, rou::PwmHandle* backLeftMotor)
    : m_holonomicDrive(frontLeftMotor, backLeftMotor, frontRightMotor, backRightMotor)
    {
    }
    
    // ...

private:
    rou::HolonomicDriveModule m_holonomicDrive;
};
```
The constructor simply takes pointers to the different handles that are used for this mode and passes them to the constructor of the new `m_holonomicDrive` member variable. Drivetrains modes require handles for the motors of the four wheels. Now let's modify the `HolonomicMode`'s other methods:
```cpp
    void load() override
    {
    }

    void unload() override
    {
        m_holonomicDrive.move(0, 0, 0);
    }

    void update() override
    {
        m_holonomicDrive.move(127, 0, 0);
    }
```
We do not have to do anything in the `load()` method since the pins have already been initialized by the `HandleManager` and we do not want to initialize them again. The `unload()` method here stops the robot so it doesn't continue moving if we change the mode. Finally, the `update()` method will continuously move the robot forward at full speed by calling the module's [`move()`](https://vanier-robotics.github.io/docs/robot-utils/classrou_1_1_holonomic_drive_module.html#a18f3a6cc59979599fb45cd58f8b697d7) method. For a holonomic mode, the first parameter is the forward channel, the second is the yaw channel (rotation) and the third is the strafe channel (left-right movement). You can find the other modules and the arguments you can pass to activate them [here](https://vanier-robotics.github.io/docs/robot-utils/hierarchy.html). We also have to change the way we create our `HolonomicMode` object:
```cpp
IdleMode idleMode;
HolonomicMode holonomicMode(&frontLeftMotor, &frontRightMotor, &backRightMotor, &backLeftMotor);
// ...
```
Now, let's get to testing!

# Testing it out
Now that our robot can physically move, we can't have it connected to the computer, so we can get rid of all the `Serial.println()` calls as well as the `Serial.begin(9600)`. In fact, these tend to slow the program by a lot, so make sure you remove them once you're done using them! If you run the code now, your robot should start moving forward almost instantly. Make sure it doesn't go to far! In the next tutorial, we will go over how you can [control your robot](https://github.com/Vanier-Robotics/RobotUtils/wiki/Setting-up-the-Inputs-(new)) with the `Controller` class.