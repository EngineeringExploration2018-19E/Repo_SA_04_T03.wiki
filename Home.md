# Conceptual Design 
##  Task 2.1 : Problem definition for the given need statement:
The problem  is to design a robot for a robot manufacturing company which can make sand art for then to showcase in exhibition considering this we have to design a robot which is use friendly, which is easily portable, rigid in support and it should be able to perform tasks within the time limit effortlessly. The cost of the robot should be 80-100 cm in length and 20-30 cm in height. The dimensions of the sand plate is is supposed to be 60-70 cm square. The weight of the robot should not exceed 5 kg. the depth of the sand layer is supposed to be 2 inches. The execution time for the making of design should be less than 7 minuted. The robot should be able to take input of the design from the user and accordingly design it on sand plate. It should be able to indicate the completion of the design making process by a signal. The robot should be able to make at least 2 designs on the sand plate.
##  Task 2.2: Use case to represent the above system:
![img_20180921_224536](https://user-images.githubusercontent.com/42507641/45896345-7d320c00-bdf1-11e8-983a-71b00df556d0.jpg)
##  Task 2.3: Functional Structure:
|Use cases|Sub functions|
|---------|-------------|
|* Use case 1|* Sub functions|
|Selecting the design|1. Enter the command|
|                    |2. The machine should read the input.|
|                    |3. The machine should accept the command|
|                    |4. The machine should display the command|
|                    |5. Sending the signal of input message to micrcontroller|
|* Use case 2|* Sub functions|
|Impressing the selected design on the sand plate|1.Coordinated movement of the parts along the lines of input| 
|                                                |2.Progress of the designing process with stable process (duration)|
|* Use case 3|* Sub functions |
|Indication if the completion of the process of designing|1. Completion of the process| 
|                                                        |2. Detecting the completion|
|            |3. Display or indicating the completion|
## Task 2.4: Listing inputs, outputs of the system and representation of the black box.
|Inputs|Outputs|
|------|-------|
|1. Energy|1. Indicate selected design|
|2 .Data|2. Display design|
### Black box:
![img_20180921_204015](https://user-images.githubusercontent.com/42507641/45896134-cfbef880-bdf0-11e8-95a4-6e7156c711b9.jpg)
## Task 2.5: Glass box representation of the above system:
![img_20180921_203924](https://user-images.githubusercontent.com/42507641/45896281-41974200-bdf1-11e8-9e87-e24fdbb8d5fa.jpg)
## Task 2.6: The morphological chart:
|Functions|Means 1|Means 2|Means 3|Means 4|
|---------|-------|-------|-------|-------|
|Selection of design|develop an app|Give display facility in the machine|Pre-progrmmed design|Voice control|
|Process of making design|Conveyor belt|Pulley|Causing the motion using magnet|Robotic arm|
|Indication of design|Send message to the app|L.E.D indication|Machine turns off by itself|Beep indication|
## Task 2.7: conceptual models:
![img_20180921_204035](https://user-images.githubusercontent.com/42507641/45896024-81a9f500-bdf0-11e8-935f-f5c27c1b4e74.jpg)
![img_20180921_204107](https://user-images.githubusercontent.com/42507641/45895628-4f4bc800-bdef-11e8-9747-530341e8238a.jpg)
![img_20180921_204120 1](https://user-images.githubusercontent.com/42507641/45895693-786c5880-bdef-11e8-9b24-d7779fcb7c6d.jpg)
![img_20180921_204140](https://user-images.githubusercontent.com/42507641/45895735-9a65db00-bdef-11e8-8754-1ccc78da62d2.jpg)


