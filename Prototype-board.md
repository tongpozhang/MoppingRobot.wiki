In the process of testing, to observe the motor drive more conveniently and intuitively, four LEDs are connected in parallel at the output end of the circuit. By observing the on and off of the LEDs, we can know whether the motor is driven. 8 freewheeling diodes can prevent sudden change of voltage and current and protect circuit. The peak output current of L298N is 2A and logic supply voltage is 5V. The 2 IN4004 diodes is chosen to be paralleled at every output end to avoid self-inductance. The selection reason is that its repetitive reverse voltage is 400V and forward current is 1A, which meet the requirement of output circuit. At the same time, IN4004 is cheap and easy to access. The capacitors paralleled at two power sources are filter capacitors.  

L298N has four pins of input which connect to Raspberry PI, receiving the digital signal from it while four output of L298N are connected to motors to control its rotation. According to the IN1, IN1, IN2 and IN3, IN4 sent by Raspberry PI, the rotational direction of the motor can be determined. Using these pins, we actually control the switches of the H-Bridge inside the L298N IC. Then, the output pulses for enabled terminals.  

The circuit can utilize the Voltage Regulator(78M05) to obtain 5V logic level from the power supply. However, to protect the chip of the 78M05 from damage, when the drive voltage is 12v or greater, an external 5v logic supply should be used. We use 5V supply source of Rasberry PI as logic supply.  

![image1](https://github.com/tongpozhang/MoppingRobot/blob/master/image/15.png)  

The picture of the prototype testing with the LED inserted can be seen in the following.  

![image1](https://github.com/tongpozhang/MoppingRobot/blob/master/image/hd1.jpg) 