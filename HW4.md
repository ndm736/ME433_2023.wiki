Once you have designed and tested a circuit in a breadboard you should transfer it to a permanent, soldered solution to prevent wires from falling out. A PCB, or printed circuit board, is designed in software and ordered from a "board house". Depending on complexity, PCBs can be made for a few tens of dollars and delivered within a week (shipping is most of the cost!). I will order enough of the PCBs that I have designed so that you can use mine, but if you want you can order the PCB that you will design for your own, custom board.  

 orders from [PCBway](https://www.pcbway.com/), other common board houses are [OSHPARK](https://oshpark.com/), [JLCPCB](https://jlcpcb.com/), and [SeeedStudio](https://www.seeedstudio.com/fusion_pcb.html) (I have a sneaking suspicion that all of them are manufactured in the same factory). There are also some manufacturers closer to Chicago, like [Twisted Traces](https://www.twistedtraces.com/) over by O'Hare and [Advanced Circuits](https://www.4pcb.com/) in Colorado, but they tend to be more expensive.  

A PCB is designed in several steps in a 2d CAD software. We will use the open source [Kicad](https://kicad.org/).  

the [free version](https://www.autodesk.com/products/eagle/free-download) of [Eagle](https://www.autodesk.com/products/eagle/overview). Industry tends to use [Cadence](https://www.cadence.com/en_US/home/tools/pcb-design-and-analysis.html), and

The steps are:
1. Collect datasheets for all the components and make a library of parts
2. Draw the circuit diagram (netlist)
3. Draw the layout (the actual wires)
4. Generate the files (Gerber files) and send to the board house

Using Eagle, this means we will make a library (.lbr file), then a schematic (.sch), then the layout (.brd file), and finally the gerbers (7 different file types). We will double check the gerber files by viewing them online, and another good check is to print the design on paper and put the chips on the paper to make sure that they fit. Eagle has good error checking to prevent short circuits, but there is plenty of opportunity for us to introduce design errors by flipping pins or designing parts upside down.  

A PCB is made of FR4 (a type of fiberglass), with copper on either side etched to form wires, solder mask on top of the copper (to protect the copper from shorts and oxidation), and silkscreen print for labels. Plated holes called vias connect the copper through the FR4.  

Here is the list of components that will go on the board:  

* PIC32MX170F256B, plugged into a [socket](https://www.digikey.com/en/products/detail/on-shore-technology-inc/ED281DT/4147600)
* Pololu [3.3V regulator](https://www.pololu.com/product/2842)
* [Slide switch](https://www.digikey.com/en/products/detail/c-k/JS202011CQN/1640097)
* 3mm LEDs
* 1/4W resistors
* 0.1uF and 10uF capacitors
* Pushbuttons
* Adafruit [CP2104 Friend](https://www.adafruit.com/product/3309)
* SSD1306 128x32 I2C [OLED display](https://www.amazon.com/Organizer-Display-SSD1306-3-3V-5V-Arduino/dp/B07WJZF4T6/ref=sr_1_8?keywords=SSD1306&qid=1649295974&sr=8-8)  

We will use the slide switch to change between the CP2104 power source and a battery.   

In a few weeks I will give you another PCB that holds an h-bridge, a Raspberry Pi Pico, and some other goodies. Your PCB must be able to communicate with this PCB, so you must have header pins on the side of your board in a specific place and order, copy the information from my board layout below.  

The related Eagle files are in [here](https://github.com/ndm736/ME433_2022/tree/main/eagle).  

Here is my circuit diagram:  
![PIC32MX 2022 circuit diagram](https://github.com/ndm736/ME433_2022/blob/main/eagle/me433-2022-sch.png)  

Here is my board layout:  
![PIC32MX 2022 board layout](https://github.com/ndm736/ME433_2022/blob/main/eagle/me433-2022-pcb.png)  

Follow along with the following videos to make your library, schematic, and board layout:  

[Make an Eagle library 2022](https://youtu.be/gEhwrjGiKQI)  

[Make an Eagle schematic 2022](https://youtu.be/_n-xrP97hdM)   

[Make an Eagle board 2022](https://youtu.be/Q8Gru7l4KT8)  

[Make an Eagle library 2021](https://youtu.be/yBeBbdB5kKs)  

[Make an Eagle schematic 2021](https://youtu.be/8Z8a0uGpT6w)  

[Make an Eagle board 2021](https://youtu.be/Z0DuaV06cbw)  

New this year: it is not necessary to use the Sparkfun CAM file to generate the gerber files. Instead, use the built-in CAM file by clicking the CAM processor button or the Generate CAM data button. If you use the CAM processor, you can edit the CAM file to include layer 200 in the silkscreen gerber file, to include bitmap images. Remember to double check your gerber files in a third party web viewer, like from [Seeed Studio](https://www.seeedstudio.com/fusion_pcb.html). Sometimes the drill file is not added to the right folder, you may need to copy it out of the CAMOutputs/DrillFiles folder into CAMOutputs/GerberFiles.  

**Make a folder called HW4 in your git repo and add your eagle files, including an image of the schematic and an image of the board layout. Submit a link to the folder in Canvas. If you want to order you board, message me so I can do a quick check before you place the order**