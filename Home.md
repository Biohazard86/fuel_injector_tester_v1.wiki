Welcome to the fuel_injector_tester_v1 wiki!
![](https://i.ibb.co/VH3CSrY/1618995771602.jpg)

# Arduino based fuel injector tester

***

## 1. Components: 
* Arduino board (Uno, nano,...)
* 16x2 I2C screen
* PCB board
* 10k resistors
* IRL540N mosfet
* Button
* 10K potentiometer
* Wires
* LiquidCrystal_I2C library ([Upload here](https://github.com/Biohazard86/fuel_injector_tester_v1/blob/main/LiquidCrystal_I2C-1.1.2.zip))


***

## 2. Demo
When we start the Arduino, we can see my name and the name of the proyect.
Then the arduino show us this menu:

![menu_img](https://i.ibb.co/pXtCVz9/1618995771615.jpg)

* Where you can choose the **HZ** of the signal, this means the RPM of the "engine".
Remember: HZ = seconds ^-1, then RPM: HZ*60

* Also you can choose the **DC (Duty cycle)** this means the % that is "High". The tester never allow to go up 75-80%, it can be dangerous for the injectors

In this img you can se both parameters:
![explain](https://i.ibb.co/KzycstT/imagen.png)
