# Regular progress updates
**(Page created 16th February)**

In this page, regular progress updates will be made to track the project's status. These updates will include notes on what is going well, what challenges have been encountered, and any adjustments that need to be made to the project plan. **This page was created 16th February. All updates will be documented from this date onwards. Previous pages documenting my previous work have been created prior to this date**

---
### **Feb 15 and 16th**
After extensive research the past two days lots of products have been ordered, closing an essential GitHub issue ( project task) with a large comment containing a list of all the ordered items which should arrive within a couple of days. Link to issue and comment:
https://github.com/FaalFlew/Mapping-Robot-Computer-Vision/issues/16#issuecomment-1948440112

### **Feb 22 and 23rd**
With more than expected amount of research and debugging, I have now managed to get started with the PI 5 connected to an SSD. I have also become somewhat comfortable with using the PI 5 over the past 2 days.
Link to issue comment with an update and some pictures attached:
https://github.com/FaalFlew/Mapping-Robot-Computer-Vision/issues/12#issuecomment-1961948617

### **Feb 29 and March 1**
Tested some of the sensors, got the camera working. figured resistors are needed for the ultrasonic in order not to damage the pi 5.

### **March 7 and March 8**
added servo motor, MPU-6050, breadboard and jumper wires to the hardware. I was able to set up YOLOv8 for object detection. Task 2.2 was not complete, I was unable to test the ultrasonic (unexpected issue with delivery of resistors, store encountered stock error).

### **March 14 and March 15**
Completed some courses and tutorials on the use of 3d printers and fusion 360. The goal is to 3d print a customized robot platform to fit all the sensors required for the project.

### **March 18 and March 19**
Recently it has been discovered that finding a robot which is customized specifically and is compatible with this projects requirements, is extremely difficuly and nonoptimal. The focus has shifted since, and one of the main goals as of now is to create my own robot. This required learning fusion 360 and 3d printing, diving deeper into the electronics world and applying vital concepts in electronics, physics and design to make correct purchase decisions with compatible parts, both electronically and physically.

Given the above statement, I added Robot related part of the product backlog in the **product backlog**

Researched more of the required hardware for the robot setup. Added DC motors, motor driver (specifics undecided), Wheels (specifics undecided), battery pack, screws (nuts and bolts), FlySky transmitter and FS-iA10B reciever to the collection of hardware required for the project.

Deconstructed old remote controlled cars to extract information on how they are built and setup. https://github.com/FaalFlew/Mapping-Robot-Computer-Vision/issues/21#issuecomment-2010440629

### **March 20, March 21 and March 22**
Tested Two different TOF sensors with Arduino uno, none of which worked. Both gave error in script. Either the relevant Arduino uno pins are failing or the script.

Researched voltage regulators, motors, wheels, soldering kit and solder flux.

Researched the general connections and setup of the robot components.

Further advancements in the learning of fusion 360 for 3d modelling.

### **March 24 and March 25**
Research various steering mechanisms and the different methods / drive systems that can be used to make a robot rotate. Decided to use the differential drive method, and potentially at a later point if I'm able to, upgrade to servo mechanical steering.

### **March 27, March 28 and March 29**
Researched and decided the specifics of the wheels, rims including dimensions and material. Decided to use two 'Off Road Buggy Tires Wheel', and one castor wheel with rubber tire.

Researched motor drivers and speed regulators, added new motor drivers and speed regulators to the project.

Researched battery holders and battery types to be used for the system.

Added a script to control the servo motor from raspberry pi, can potentially respond to signals from transmitter.

Regarding the robotics part of the project, the pace of progress is going as expected. While the mapping part of the project is lagging behind expectations.

### **March 31**

Updated hardware requirements and updated product backlog. Introduced the **Website related part of the product backlog**

Research batteries and battery voltage, current, voltage regulators... etc, required for the different components in the robot system
With the addition of the robotics and website related tasks in the product backlog, the project plan has been updated and adjusted accordingly.

Most of the research is done, mainly research of the voltage requirements and batteries to use for the entire system is what's left. I expect  most of next month to be used for intensive development and setting up the entire robot system.

### **April 1, April 2 and April 3**
Researched buck converters, ESC, speed regulators, motor drivers, batteries, wire connectors and transmitters and receivers.
https://github.com/FaalFlew/Mapping-Robot-Computer-Vision/issues/38#issuecomment-2040694889

### **April 4 and April 5**
Wrote script to get yaw angle from mpu6050. Soldered MPU6050 header pins. First time soldering, did not go well, messed up the the electronic device, might have touched some SMD with the hot wield by accident. I have a spare MPU6050 will try more carefully soldering next.

### **April 8, and April  9**
soldering trouble was due to lack of flux, the solder did not have enough flux. Messed up the second MPU6050, solder has to be removed with wick.

### **April 11 and April 12**
Got started with the lidar on windows, looking for ways to connect the lidar was troublesome initially.

tried to get started with lidar with raspberry pi 5 bookworm, encountered difficulties as ROS is not compatible with bookworm. Docker has to be installed and ROS 2 has to be run via docker container. Tried multiple methods, with no success.

https://github.com/FaalFlew/Mapping-Robot-Computer-Vision/issues/39#issuecomment-2053742147

### **April 15, April 16 and April 17**

Tested some of the motors motors and the encoders, sketched some attachment methods, decided on the direct coupling method between the wheels and the motors.

explored some chassis and frame design options.

### **April 18 and April 19**
designed a cover plate for the lidar.

3d printed cover plate for lidar.

https://github.com/FaalFlew/Mapping-Robot-Computer-Vision/issues/43#issuecomment-2073486740

### **April 22 and April 23**
Designed and 3D printed hex nuts and motor bracket/ mount.

Allowed the motor to be attachable.

Soldered battery holder wires onto the respective motor terminals.

### **April 24, April 25 and April 26**

Designed and 3D printed custom chassis.

Designed walls that can be attached to the robot chassis.

attached motors, wheels, chassis and other necessary components to make the first version of the robot:
https://github.com/FaalFlew/Mapping-Robot-Computer-Vision/issues/45#issuecomment-2080126400

### **April 28 and April 29**

Spent all day trying to get the l298N motor driver to work in order to control the motors. It doesnt really work, sometimes there are blips of motor movement when i put a conductive material at certain pins. Either it requires 18650 batteries instead of AAA batteries due to a possible higher current requirement , or it simply does not work with 12v motors.

Its not the best motor driver, but the point was to start off with this one just to know how to set up these motor drivers as an introduction, however I will move on to using other motor drivers.

### **April 30**

designed and 3d printed wall cover for chassis.
https://github.com/FaalFlew/Mapping-Robot-Computer-Vision/issues/47#issuecomment-2088405229

### **May 1, May 2 and May 3**
Researched battery requirements more extensively for the project.

Got started with the website. set up the web server but was not able to generate a self assigned SSL certificate for website in order to use HTTTPS, failed after a few attempts.

Decided on the programming languages to use for the website and mapping, JavaScript and HTML 5 Canvas.

### **May 4, May 5, May 6, May 7, May 8, May 9 and May 10**

Worked mostly mostly on website, configuring batteries, testing..etc.


