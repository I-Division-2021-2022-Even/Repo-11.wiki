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


