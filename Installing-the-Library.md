For this tutorial, it is assumed that the Arduino IDE is already installed on the computer. The recommended version (and the one used for this tutorial) is the new 2.X version.

# Dependencies

This library has a few dependencies which must all be downloaded and properly installed first.

## 1. CrcLib and ArduinoExtra
These two libraries can be installed in a very similar fashion. They can be downloaded at:
* `CrcLib`: https://robo-crc.ca/participant-portal/ (click on the CrcLib button)
* `ArduinoExtra`: https://github.com/Vanier-Robotics/ArduinoExtra/releases/tag/v1.0.0 (download `ArduinoExtra.zip` under the `v1.0.0 stable` section)
Then, extract both of the downloaded files in Arduino's `libraries` folder. On Windows, this should be `Documents\Arduino\libraries`. For CrcLib, all the subfolders must be copied at the root of the libraries folder, while the ArduinoExtra file can be unzipped in its own folder. You can check the screenshot in the *Installing RobotUtils* section of this tutorial to make sure you did things correctly here. See [here](https://robocrc.atlassian.net/wiki/spaces/AR/pages/616628258/Programming+the+CrcDuino) for more info on how to install CrcLib.

## 2. [Paul Stoffergen's Encoder library](https://www.arduino.cc/reference/en/libraries/encoder/)
This library can be installed directly from Arduino's package manager. See the following screenshot for the installation procedure.
[[img/install-encoder-lib.png|alt=encoder-library-installation-instructions]]

# Installing RobotUtils
This library can be installed similarly to `ArduinoExtra`. Navigate to the [releases]() page and download `RobotUtils.zip` under `v1.0.0 stable`. Note: this is the version that was used during the Avia 2023 competition. However, it is likely to be updated soon. Some tutorials will refer to a newer version, which can be downloaded under the `v1.1.0 unstable` section. Then, unzip it in the same `libraries` directory on the computer. In the end you should see the following folders:
[[img/libraries-folders.png|alt=libraries-folders]]

You might have more if you have used Arduino in the past, but that will not cause any issues. The file structure should look somewhat like this:
```
└─ libraries
    ├─ ArduinoExtra
    │   └─ ...
    ├─ CrcDependency_Adafruit_NeoPixel-master
    │   └─ ...
    ├─ CrcDependency_xbee-arduino-master
    │   └─ ...
    ├─ CrcLib
    │   ├─ README
    │   └─ ...
    ├─ Encoder
    │   └─ ...
    ├─ RobotUtils
    │   └─ ...
    └─ ...
```
At this step, make sure you see README and/or LICENSE files in each subdirectory of your libraries folder, particularly in the CrcLib one, as noted above.

# Making sure everything works
Now, open the Arduino IDE and paste in the following sample code:
```cpp
#include <RobotUtils.h>
#include <CrcLib.h>

using namespace Crc;

void onButtonPressed(bool isPressed)
{
  if (isPressed)
  {
    Serial.println("Button was pressed!");
  }
  else
  {
    Serial.println("Button was released!");
  }
}

rou::Controller controller;

void setup() {
  Serial.begin(9600);

  CrcLib::Initialize();

  controller.bindButton(BUTTON::START, onButtonPressed);
}

void loop() {
  CrcLib::Update();

  if (CrcLib::IsCommValid())
  {
    controller.update();
  }
}
```
If you try compiling right away without changing the board, you should have the following error:
[[img/wrong-board-error.png|alt=wrong-board-error]]
This is normal. Now, try changing the board to `Arduino Mega or Mega 2560`. Everything should compile successfully and you can move on to [Creating your First Mode](https://github.com/Vanier-Robotics/RobotUtils/wiki/Creating-your-First-Mode).
