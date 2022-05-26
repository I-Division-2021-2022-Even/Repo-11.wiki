# Pertinent Information Gathering
## 1.Building the Alarm Clock from scratch
![image](https://user-images.githubusercontent.com/105161047/169881406-7bf82b4a-4efc-48cd-bc56-7b7104c51cbb.png)


### **Components:**
![image](https://user-images.githubusercontent.com/105161047/169879770-aa890bca-6c30-4c7e-a04b-c86000aac15f.png)
### **Seven Segment Display**
The clock is made of six seven segment displays which make up the display. Each digit made of seven segments and every segment made of 3 LEDs in parallel. So a simple calculation gives that there are  21 LEDs in each seven segment display. And all six digits take 126LEDs. But as I said in the parts list you will need 130 LEDs and the other 4 LEDs are going to be used as dots that separate the hours, minutes and the seconds. I made a common cathode display which means the all the negatives leads are connected together. Now you will need to choose the right resistor for current limitting to 3 LEDs in parallel. The calculation is simple and goes like this:
         R=(Vcc-Vled)/(Iled*3)
where R= resistor value Vcc= The voltage that is supplied Vled=the forward voltage on the LED lled=the current the LED takes. You should always take a value a little bit bigger then the one in your calculation just to be safe side.
### **Working**
This kind of display calls for a large amount of pins to power it out so a special technique is needed.I used multiplexing.Multiplexing works by switching between the digits one by one very fast and by so creating a illusion that all of the displays are working in the same time.This works by connecting each segment to the same one on a different digit  and by so you will have only seven segments that are all the same for all the digits.And you can choose what digit you want to power by connecting the negative leads of the display to ground and sending the data to the positive segment leads.The scanning of the display is accomplished by the [4017  decade counter](http://www.doctronics.co.uk/4017.htm) because I wanted to save some pins on the arduino, to control it you will need just 2 arduino pins.The 4017 connects the grounds one by one and by so it scan the display
### **Schematic**
![image](https://user-images.githubusercontent.com/105161047/169881112-c345361f-d64e-4c1e-aeb6-a492b6f5dd34.png)
### Source:
https://user-images.githubusercontent.com/105161047/169881175-a8f6dc16-85b7-4ab7-8157-4d12c8365e4c.png

## 2. Slapping Alarm Clock
![image](https://user-images.githubusercontent.com/105161047/169884405-d7d46f0b-e2b2-441b-9170-76ef44630169.png)
### **Components**
1. Foam Sheet
2. 3D Printer
3. A Tarduino 2560 board
4. Cables
5. Large
6. Short
7. Servo
8. RTC ds3231
9. 10 leds
10. Silicone | Silicone gun
11. TM1637
12. 4*4 keypad
13. 1 Buzzer
14. 2 Push-button
15. Linear IR LED Sensor (it is the same thing, however it has 2 different names)
16. 1 Mini Bread 
17. Board
18. Ice Cream Sticks
19. small pen-spring

### **Working**
![image](https://user-images.githubusercontent.com/105161047/169885109-8ccd8967-a1cd-427e-98eb-a2391212c8e4.png)
### **Source**
 https://www.instructables.com/Slap-Alarm-Clock/

## 3. Prototype of Puzzle Box
![image](https://user-images.githubusercontent.com/105161047/169889161-fe5c3305-92ee-4179-9bed-0e215b46e580.png)
![image](https://user-images.githubusercontent.com/105161047/169889185-f358193c-e34b-4bcf-8077-3d7c419b9c04.png)


https://youtu.be/S6qrOIQNFUw

Sample Video: 

https://user-images.githubusercontent.com/105161047/169887563-3c38c7c3-3903-4235-9d98-96a7bf835741.mp4

### **Components Required**
Tools:

1. Table Saw
2. Drill Press
3. 3/8" Forstner Bit
4. 1 1/4" Forstner Bit
5. Router and Chamfer Bit (optional)
6. Ruler
7. Pencil
8. Sander

Material:

1. Wood Block: 3" x 3" x 3"
2. Dowel: 1 1/4" Diameter x 3" Long
3. Dowel: 3/8" Diameter x 6" Long
4. Glue/Epoxy
5. Magnet: 5mm Diameter x 2mm Thick (x4)
6. Steel Ball: 3/8" Diameter (x2)

### **Working**
The solution involves smacking the block against the two correct faces as shown in the video. This allows the balls to drop into the unlocked position. The 3/8" Dowel on the one end references the sides where the ball will be recessed (unlocked). The ball rolling back and forth in that hole is just a decoy.

Once locked with both balls, it should be a challenge for anyone to figure it out. With two locks, you don't know when you have reached half the solution. In addition, you might inadvertently set it back to lock with more smacks. Knowing the correct sides to hit is the key to solving it.

### **Schematic**

![image](https://user-images.githubusercontent.com/105161047/169888113-fa3a956f-7c84-490e-84e4-e8b1b55ebed4.png)
![image](https://user-images.githubusercontent.com/105161047/169888945-559a3e06-7591-4106-9d50-1f5fe234c0a4.png)

### **Source**

https://www.instructables.com/Dowel-Lock-Puzzle/


