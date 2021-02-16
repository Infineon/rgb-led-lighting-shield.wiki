### Overview

In this quick tutorial we will go through one of the RGB LED Lighting Shield examples available in Arduino.

### Required experience

* Experience level: beginner 
* Basic computer user level
* Basic programming skills (C/C++)
* Basic soldering skills (recommended)

### Required Hardware


Name         | Picture |
---          |---      |
[RGB LED Lighting Shield with XMC1202](https://www.infineon.com/cms/de/product/evaluation-boards/kit_led_xmc1202_as_01/) | <img src="img/RGB-Shield-XMC1202.jpg" width=100> |
**OR** |
[RGB LED Lighting Shield with XMC1302](https://www.infineon.com/cms/en/product/evaluation-boards/kit_xmc_led_dali_20_rgb/) |<img src="img/RGB-Shield-XMC1302.jpg" height="100px"> |
RGB LED Stripe |
External power source (depending on the used LED stripe) |
Small screw driver (recommended to attach the cables) |
Pin headers |
Micro-USB to USB-A cable |

### Required Software

* Windows 10
* [Segger J-Link](https://www.segger.com/downloads/jlink)
* [Arduino IDE](https://www.arduino.cc/en/main/software)
* XMC-for-Arduino (Installed with Arduino IDE)
* This library (Installed with Arduino IDE)

### Tutorial

#### Software Installation

0. **Install Arduino IDE**. If you are new to Arduino, please [download](https://www.arduino.cc/en/Main/Software) the program and install it first.

1. **Install XMC Board**. The official Arduino boards are already available in the Arduino software, but other third party boards as the Infineon XMC MCU based need to be explicitly included. Follow the instructions in the [link](https://github.com/Infineon/XMC-for-Arduino#installation-instructions) to add the XMC board family to Arduino. 

2. **Install the library**. In the Arduino IDE, go to the menu *Sketch > Include library > Library Manager*. Type **led-dali-kit** and install the library.

    <img src="img/ard-library-manager.png" width="500">
<!-- TODO: Bild ändern zur RGB-Shield-Library -->

#### Hardware Setup

The RGB LED Lighting Shield just need to be stacked on the Arduino Uno microcontroller board. See next picture. This can also be done with the XMC1100 Boot Kit or the XMC4700 Relax Kit. See next pictures. 

Arduino Uno | XMC1100 Boot Kit  | XMC4700 Relax Kit     |
---         | ---               | ---                   |
<img src="img/Shield_Uno.png" width="250"> | <img src="img/Shield_Bootkit.png" width="250"> | <img src="img/Shield_Relaxkit.png" width="250"> |

Then simply connect it to your computer with a USB cable. 

#### Ready To Go!

With everything ready, now we are going to upload and run one of the library examples. 

**1. Select the board**

Once installed, you can select the one of the supported board from the menu *Tools > Board:...* and configure its parameters.

Then we simply need to install the library to use it in your project:

**2. Include it in your sketch**

With the library installed in the Arduino IDE, you can include it from the menu *Sketch > Include Library > rgb-led-lighting-shield*. The header ``` #include <rgb-led-lightings-shield-ino.h> ``` will be added to your sketch. You can also open and test one of the examples provided in  *File > Examples > RGB LED Lighting Shield*

Open one of the examples: *File > Examples > RGB LED Lighting Shield > Change_Color_Single_Channel*. 

After selecting the board (*Tools > Board > Arduino Uno*), and the proper COM port ( *Tools > Port*), the example sketch can be verified <img src="img/ard-verify-button.png" width="17"> and uploaded to the target <img src="img/ard-upload-button.png" width="17">. 

Finally, we can check the monitor output <img src="img/ard-serial-button.png" width="17">. Do not forget to select the proper baudrate (9600 in this case). Now you can press *ENTER* to navigate through the different actions in this test sketch. The serial monitor will always tell what happens at the moment and you always have to actively navigate to the next action with *ENTER*.
There are also some sketches which only require to press *ENTER* at the end to restart the sketch (see below).

<img src="img/serial_output.gif" height="230px">
