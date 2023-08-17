![Servo-Motor](https://github.com/RoboRaceOrg/AlphaMu/assets/139197095/358c1790-3882-43c8-b06d-68528ab495a2)
![Servo-Motor-Wires](https://github.com/RoboRaceOrg/AlphaMu/assets/139197095/b9c19c15-863c-4e5b-baca-deafdc606c91)

## Servo Motor Wire Configuration
<html>
<body>
<!--StartFragment-->

Wire Number | Wire Colour | Description
-- | -- | --
1 | Brown | Ground wire connected to the ground of system
2 | Red | Powers the motor typically +5V is used
3 | Orange | PWM signal is given in through this wire to drive the motor

<!--EndFragment-->
</body>
</html>

## TowerPro SG-90 Features
Operating Voltage is +5V typically
Torque: 2.5kg/cm
Operating speed is 0.1s/60°
Gear Type: Plastic
Rotation : 0°-180°
Weight of motor : 9gm
Package includes gear horns and screws

## SG-90 Servo Motor Equivalent
MG90S Metal Gear, MG995 High Torque Metal Gear, VTS-08A Analog Servo

## Selecting your Servo Motor
Most of the hobby Servo motors operates from 4.8V to 6.5V, the higher the voltage higher the torque we can achieve, but most commonly they are operated at +5V.  Almost all hobby servo motors can rotate only from 0° to 180° due to their gear arrangement so make sure you project can live with the half circle if no, you can prefer for a 0° to 360° motor or modify the motor to make a full circle. The gears in the motors are easily subjected to wear and tear, so if your application requires stronger and long running motors you can go with metal gears or just stick with normal plastic gear.

Next comes the most important parameter, which is the torque at which the motor operates. Again there are many choices here but the commonly available one is the 2.5kg/cm torque which comes with the Towerpro SG90 Motor. This 2.5kg/cm torque means that the motor can pull a weight of 2.5kg when it is suspended at a distance of 1cm. So if you suspend the load at 0.5cm then the motor can pull a load of 5kg similarly if you suspend the load at 2cm then can pull only 1.25. Based on the load which you use in the project you can select the motor with proper torque. The below picture will illustrate the same.

![Servo-motor-torque](https://github.com/RoboRaceOrg/AlphaMu/assets/139197095/3a2302ae-551c-4ee8-8c16-80d65154b8cb)

## How to use a Servo Motor
After selecting the right Servo motor for the project, comes the question how to use it. As we know there are three wires coming out of this motor. The description of the same is given on top of this page. To make this motor rotate, we have to power the motor with +5V using the Red and Brown wire and send PWM signals to the Orange colour wire. Hence we need something that could generate PWM signals to make this motor work, this something could be anything like a 555 Timer or other Microcontroller platforms like Arduino, PIC, ARM or even a microprocessor like Raspberry Pie. Now, how to control the direction of the motor? To understand that let us a look at the picture given in the datasheet.

![how-to-use-servo-motor](https://github.com/RoboRaceOrg/AlphaMu/assets/139197095/52074142-9966-4e95-943e-e477b0c6d285)

From the picture we can understand that the PWM signal produced should have a frequency of 50Hz that is the PWM period should be 20ms. Out of which the On-Time can vary from 1ms to 2ms. So when the on-time is 1ms the motor will be in 0° and when 1.5ms the motor will be 90°, similarly when it is 2ms it will be 180°. So, by varying the on-time from 1ms to 2ms the motor can be controlled from 0° to 180°

## Applications
Used as actuators in many robots like Biped Robot, Hexapod, robotic arm etc..
Commonly used for steering system in RC toys
Robots where position control is required without feedback
Less weight hence used in multi DOF robots like humanoid robots

## SG90 Servo Motor Dimensions

![servo-motor-dimensions](https://github.com/RoboRaceOrg/AlphaMu/assets/139197095/8d09b3f5-f48c-4a45-a0fb-86217fd0a245)
