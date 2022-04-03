## MOTOR SIZING AND BATTERY SIZING
TYPES OF FORCES | FORMULA|
----------------|--------|
1.Vertical force|F= W = mg|
2.Horizontal force|F = MuW|
3.Inclined force| F = MuFa+mg(sin(theta)+Mucos(theta))

***

### Given data
SL.NO| MATERIALS| DENSITIES|
-----|----------|----------|
1.| Acrylic| 1.185g/cm^3|
2.| Steel| 8.05g/cm^3|
3.| Aluminium | 2.70g/cm^3|
4.| Rubber | 1.522g/cm^3|
5.| Foam sheet| 1g/cm^3|
6.| PVC | 1.38g/cm^3|
7.| Wood | 1g/cm^3|
***

### ACTIVITY 1
![image](https://user-images.githubusercontent.com/97503694/161387477-6dbb7af3-ba23-4b9a-ac28-945b451da998.png)

### ACTIVITY 2
Choose adapter of a system which has a following component

*Three servo motor (Tower Pro SG-90)

*Two DC geared motor of 300 RPM,12V

*Aurdino UNO (A Tmega 328P)

*2 PIR sensors
Find the power requirements to run the equipment's given in the question.

1.] Three Servo Motors (Tower Pro SG-90).

     550*3 = 1650 mili amps or 2.75A at 5 volt. We need at least a 5v 2 amp supply.
     2A depending on how much torque is needed. But if you want the full potential power, 
     then a 5 volt 2 amp supply does the job.

2.] Two DC geared motor of 300RPM, 12 volts.

     Two DC geared motor of 300RPM, 12 volts require 12 volts 2 amps of dc power supply,
     even 1 amp works but as we are using 2 motors and even there some torque on the shafts 
     of the motors 2 amps is required.

3.] Arduino Uno (AT mega 328P).

     The current consumption in Arduino Uno (AT mega 328P) is about 26uA at 5V and 21uA at 3.3V.
     The current consumption in mA is 40mA at 5V and 50mA at 3.3V.

4.] 2 PIR Sensors.
 
      The PIR motion sensor can work with at least 5V. PIR sensor does not required external power supply as it connected to aurdino it takes the supply 
      voltage of aurdino 5V as works progressively..
      However, the voltage may not be enough for 
      the L78L05 voltage regulator to work reliably depending on your power supply. The datasheet 
      indicates that the dropout voltage is about ~1.7V to ~2.0V. Therefore, the PIR motion sensor's 
      minimum voltage of about ~6.7V to ~7.0V is needed.


