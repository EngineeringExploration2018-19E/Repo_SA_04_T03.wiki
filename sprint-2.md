# sprint 2:
## introduction:
in the sprint 2 for our project we introduced the rack and pinion mechanism to the rotating base created in the sprint 1 and with the help of the two relays the two dc motors (which are meshed with the gears)are controlled so that they can move linearly  according to the given delay time .
which helps us in making patterns which are circularly symmetrical  

and with thw help of the bluetooth module

we can input the design according to the needs by just changing the movement of the rack and pinion mechanism

![screenshot 2](https://user-images.githubusercontent.com/42577877/49603954-a9056c80-f9b2-11e8-9cd6-18904c6a9301.png)

#the code is as follows:





void setup()


{
serial.begin()9600://the bode rate for the input signal


pinMode(7,output);// for the first dc motor


pinMode(8,output);


pinMode(9,output);//for the secound dc motor attached to the rack 


pinMode(10,output);



}

void loop()


{char inp=serial.read();//for reading the input given to the arduino mega-2560
 
if(inp=='1')


{serial.println("first design");           //for the first design


  digital.write(7,HIGH);


digital.write(8,LOW);
delay(1500);


digital.write(9,LOW);


digital.write(10,HIGH);


delay(1000);}

if(inp=='2')                       //for the second design

{serial.println("secound design");

 digital.write(7,HIGh);

digital.write(8,LOW);

delay(2000);

digital.write(9,LOW);

digital.write(10,HIGH);

delay(2500);}
}






