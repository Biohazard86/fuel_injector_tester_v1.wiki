Welcome to the fuel_injector_tester_v1 wiki!
![](https://i.ibb.co/VH3CSrY/1618995771602.jpg)

# Arduino based fuel injector tester
## 0. Introduction

![](https://image.made-in-china.com/43f34j00TasYtGBKIMqQ/Manually-6-Cylinders-Fuel-Injector-Cleaner-and-Tester-Machine.jpg)

That machines allow us to test and clean the fuel injector of our cars and bikes (Also if you want to check the injectors of your modern mower, you can do it)
It generate a pulse signal to open the fuel injector, when the injector is "spraying" you can see if the spray is right ir not, also you can measure the flow injector (Usually in CC/MIN) to know if you have a bad injector.

Also you can clean the injectors making it spary during a "long time", with petrol mixed with a magical potion (A.K.A clean injectors fluid)

If your injectors are bad, maybe a solution is change the micro filters.
In the ramp side of the petrol injector, we have a micro filter to prevent get dirty inside

[Check this video.](https://www.youtube.com/watch?v=HZQ8qCjVgVE)

***

## 1. Components: 
* Arduino board (Uno, nano,...)
* 16x2 I2C screen
* PCB board
* 10K Injector signal resistor
* 5.1K Pull down resistors (You can use a 10K also)
* IRL540N mosfet
* Buttons
* 10K potentiometer
* Wires
* LiquidCrystal_I2C library ([Upload here](https://github.com/Biohazard86/fuel_injector_tester_v1/blob/main/LiquidCrystal_I2C-1.1.2.zip))


***

## 2. Demo
When we start the Arduino, we can see my name and the name of the proyect.
Then the arduino show us this menu:

![menu_img](https://i.ibb.co/pXtCVz9/1618995771615.jpg)

* Where you can choose the **HZ (Pulses per second)** of the signal, this means the RPM of the "engine".
Remember: HZ = seconds ^-1, then RPM: HZ*60

* Also you can choose the **DC (Duty cycle)** this means the % that is "High". The tester never allow to go up 75-80%, it can be dangerous for the injectors

* At least you can choose the **T (test duration)** in seconds. 0 seconds means an infinite test, for example; to clean an injector.
In this img you can see HZ and DC parameters.

![explain](https://i.ibb.co/KzycstT/imagen.png)

(DC about 20% in the img)

When you are in the OK option, only press the yellow button (GO) and the test will start in 3 seconds.
![Starting_test_img](https://i.ibb.co/pj1B9fs/1618995771626.jpg)
And the screen will show you the time of the test. (Not the remaining time). I know it's RUNNING. Only missclick during the tests.
![running_test_img](https://i.ibb.co/48jWGyJ/1618995771638.jpg)
A general view of the injector tester
![injector-tester_img](https://i.ibb.co/2kN6nYM/1618995771647.jpg)
