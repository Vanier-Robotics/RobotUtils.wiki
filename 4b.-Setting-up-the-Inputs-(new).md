**WARNING** This refers to the *new* version ([v1.1.0](https://github.com/Vanier-Robotics/RobotUtils/releases/tag/v1.1.0)) of RobotUtils, which was developed after the Avia 2023 competition. While it has currently never been tested, the way the `Controller` class (discussed in this tutorial) works has greatly changed in this newer version. Moving forward, we hope to be able to test this version and to make it the main, stable, one. If you wish to use this version, follows the steps from the **[Installing the Library](https://github.com/Vanier-Robotics/RobotUtils/wiki/Installing-the-Library)** tutorial. When you are about to download the library from the releases page on GitHub, select the `v1.1.0 untested` release instead.

**THIS TUTORIAL IS WIP**

We will now how to surround the update with the following if statement:
```cpp
    if (CrcLib::IsCommValid())
    {
        modeManager.update(1.f);
    }
```
This is to make sure the game controller is connected to the CrcDuino. It is not mandatory, but is recommended, since your modes will most likely depend on controller input.