## **INTRODUCTION:**

In this lab we are going to create a project in which we are going to send a sensor data to MIT app inventor and visualize it and also we are going to connect this system to Elegoo robot.

## **COMPONENTS NEEDED:**
* Elegoo robot
* Arduino Uno
* any sensor
* MIT app inventor
* LEDs
* Buzzer

youtube Link:https://youtu.be/1WZHSHVwZyQ

## **IMPLEMENTATION:**
* First thing we have to do is writing a arduino code which will have the sensor connections and robot control and alert system,we have used ultrasonic sensor for this.
* we have connected ultrasonic sensor with the arduino and when we run the code the serial monitor will display the data of the ultrasonic sensor and we are writing this data to ultrasonic sensor using serialWrite syntax of arduino into mit app inventor.
* we have created blocks in the MIT app inventor which will allow the user to select a bluetooth device and connect to it and when the bluetooth is connected we will get a notification that the data transmission has started and when the data transmission is on going, the app will plot a graph of the values that are displaying in the app,this is how we done the visualization of the sensor data.
* later,when the off button is pressed, the data transimission and bluetooth connection will be turned off.
* we have also connected this system to Elegoo robot,when the distance measured is above 300 the robot moves forward and when the distance measured is below 50 the alert system goes off and the robot moves backward,so that the collision can be avoided.
* so,that is how we implemented this system.
* you can find the images related to implementation and results can be seen below.
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.03.59%20PM%20(1).jpeg)
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.03.59%20PM%20(2).jpeg)
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.03.59%20PM%20(3).jpeg)
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.03.59%20PM.jpeg)
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.47.55%20PM%20(1).jpeg)
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.47.55%20PM%20(2).jpeg)
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.47.55%20PM%20(3).jpeg)
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.47.55%20PM%20(4).jpeg)
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.47.55%20PM.jpeg)
![](https://github.com/karishma78/Iot-robotic-programming/blob/master/LAB2/documentation/WhatsApp%20Image%202020-05-06%20at%207.47.56%20PM.jpeg)

## **LIMITATIONS:**
* The limitation that we have faced while doing this,we were planned to connect the arduino to MIT app with the help of wifi module so we could not do it until the last moment so we carried our project with the help of bluetooth module.

## **CONCLUSION:**

this lab is so helpful to learn various things in IOT field we are able to learn how to design MIT app to visualize the sensor data and we are able to control the Elegoo robot car using that data too.

even though we have faced some problems,we were able complete the lab,The main thing is we learned how to visualize it depending on the dynamic data,overall the lab is very helpful

Team members: Github Links

* Karishma yallanki https://github.com/karishma78/Iot-robotic-programming

* Rajashekar Vemula https://github.com/vemula1802/IOT-Robotic-Programming

* Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming

* sarath krishna https://github.com/sm3mb/IOT