*	Week 4  
The Raspberry Pi interface code will vary depending on the library used, so we looked up the Raspberry Pi 40-pin lookup table and finally chose the wiringPi encoding.  <br><br>
*	Week 5   
The size of the hole in the PCB board is not correct.  <br><br>
*	Week 6   
Vias should be placed farther away from the line, if placed too close to cause welding together.  
The reason for using vias is to avoid interlacing the PCB boards underneath the components. It is easy to solder the circuit without using vias before.  <br><br>
*	Week 7   
Check the PCB line needs to check the end to end and end to ground.  
The motor positive and negative and the terminal of the PCB should be carefully checked, otherwise it is easy to be confused.  
The terminal of the PCB is easy to be loose and needs to be checked from time to time.<br><br>
*	Week 8   
There are too many DuPont lines, so separate the lines with tape.  <br><br>
*	Week 9   
The ultrasonic sensor is misconnected and causes damage.  <br><br>
*	Week 11   
The Raspberry Pi was partially damaged due to PCB problems, resulting in a distance measurement of 300 cm for the ultrasonic sensor. The data is restored to the correct value after changing a PCB.  
Automatic mode algorithms have been optimized from planned snakes to spirals to random spirals.  <br><br>
*	Week 12   
When compiling code on the QT platform, modifying the window will cause the data to be discarded and will affect the program, so the obsolete data will be cleared in the source file.  
Pay attention to updating the Raspberry Pi system when installing QT, otherwise the installation will fail and spam files will be generated.  <br><br>
