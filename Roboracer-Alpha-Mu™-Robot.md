## Pins used by Alpha Mu™ Robot.

Table shows how the PINs between the Roboracer Alpha™  and the components are wired up for Roboracer Alpha Mu™. Pins 4 to 9 are all set as outputs from the Roboracer Alpha™ Arduino UNO R3 board. Pin 10 set as input for the Roboracer Alpha™ board.

![image](https://github.com/RoboRaceOrg/AlphaMu/assets/139197095/0f006b04-1c1d-4358-9877-a945dc2fe464)

![image](https://github.com/RoboRaceOrg/AlphaMu/assets/139197095/1c7d4a37-b375-49aa-ab33-b4b5d5af4adc)


![image](https://github.com/RoboRaceOrg/AlphaMu/assets/139197095/078d5cda-4045-4fde-80cc-a6ac7f71c70e)


# Testing Your Roboracer Alpha Mu™
You can test the wiring of the Roboracer Alpha Mu by downloading the [Roboracer Alpha Mu™ Firmware](https://github.com/RoboRaceOrg/AlphaMu) and uploading the Roboracer Alpha Mu™LeftWheelTest.ino.hex and Roboracer Alpha Mu™LeftWheelTest.ino.hex files onto the Arduino Roboracer Alpha.
Download the [Roboracer Alpha Mu™ Firmware](https://github.com/RoboRaceOrg/AlphaMu) as a zip file and extract its contents into a folder on your computer.  Use xLoader to upload the required file to test the wheel movements.


## To  Test  Left Wheel
1. Connect your Roboracer Alpha to a available USB socket.
1. Open xLoader
1. Browse the HEX File from Roboracer Alpha Mu™ LeftWheelTest folder. The file is called:- RoboracerAlphaMu™LeftWheelTest.ino.hex
1. Select the device E.g. In case of Arduino Uno, it's ATmega328
1. Select COM Port
1. Select right baud rate in case of Arduino Uno it's 115200
1. Finally hit Upload Button
1. Unplug  Roboracer Alpha from your computer's USB socket.
1. Insert batteries into the battery pack.
1. The left wheel of Roboracer Alpha Mu now should move forward and then backwards.  If it does not move forward but backwards, you will need to swap the positive and negative wires around on the L298N motor driver board.

## To  Test  Right Wheel
1. Connect your Roboracer Alpha Arduino to a available USB socket.
1. Open xLoader
1. Browse the HEX File from Roboracer Alpha Mu™RightWheelTest folder. The file is called:- RoboracerAlphaMu™RightWheelTest.ino.hex
1. Select the device E.g. In case of Arduino Uno, it's ATmega328
1. Select COM Port
1. Select right baud rate in case of Arduino Uno it's 115200
1. Finally hit Upload Button
1. Unplug  Roboracer Alpha from your computer's USB socket.
1. Insert batteries into the battery pack.
1. The right wheel of Roboracer Alpha Mu now should move forward and then backwards.  If it does not move forward but backwards, you will need to swap the positive and negative wires around on the L298N motor driver board.

