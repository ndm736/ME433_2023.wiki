NOT READY YET

There are three parts to this assignment. First, build and test the 3.3V regulator circuit. Second, build the minimum necessary connections for the PIC32MX170F256B. Third, write a short program to test the PIC circuit. Each section has **deliverables in bold**, these are the things that you need to turn in, and sometimes demo videos to record. Make a folder in your ME433 repo called HW2 and place all of the deliverables in it. On Canvas, submit a link to your HW2 folder, and any demo videos _(don't put the videos in your repo, just code and images)_.

### Build and test the 3.3V regulator
[Old video on making 3.3V](https://youtu.be/s3L-WF0dwgs)

Using the Adafruit Friend
 check that you have 5V between the 5V and GND pins. Use 5V as the input to the -regulator-, and see if you get 3.3V out. Add a red LED in series with a 330 ohm resistor to the 3.3V output voltage, and check the voltage again (the LED should be on!). We'll use 3.3V and ground a lot, so make the rails on your breadboard 3.3V and ground according to the color code on the breadboard.

You can use a multimeter, oscilloscope, or nScope to verify the voltages. Note that an oscilloscope or nScope need to have common ground with the circuit to get correct readings, so be sure to attach the ground from your circuit to the oscilloscope or nScope ground.

### Build the PIC32 circuit
[Old video on the minimum required PIC32 circuit](https://youtu.be/4iFpqqRoA2E) (note we're not using the external oscillator this year)

As you should always do, first draw a circuit diagram of the voltage regulator and [PIC32MX170F256B](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU32/ProductDocuments/DataSheets/PIC32MX1XX2XX283644-PIN_Datasheet_DS60001168L.pdf). This is a big circuit. [This image](https://github.com/ndm736/ME433_2023/blob/main/img/pic32mx1xx_pins.png) is a useful cheat sheet.
* Connect all VDD pins to 3.3V, all VSS pins to GND. Each VDD pin gets a 0.1uF or 1uF capacitor to GND (either value works). The capacitor is supposed to be as close to the pins as possible, to suppress noise that might make the PIC turn off if the power line fluctuates. 
* Connect the VCAP pin to a 10uF capacitor to GND (these are ceramic 10uF so they are not polarized, but note that many capacitors >1uF are made of tantalum, a conflict material, and are polarized)  
* Connect MCLR to a 10k pull-up resistor and a pushbutton to GND, this is the Reset button. 
These are the minimum connections necessary to make the PIC work, but with no inputs or outputs it is hard to tell, so we'll add an LED and a User button.
* Connect pin A4 to a green LED to a 330 ohm resistor to GND.
* Connect pin B4 to a 10k pull-up resistor and a pushbutton to GND.

Build the circuit as neatly as you can, we will use it all quarter. Power your board and make sure the 3.3V is still the correct value (no shorts). **Take a photo of your circuit diagram and a photo of your circuit**.

### Program the PIC32
Start a new project in the MPLABX IDE. By default the project is saved to a folder called MPLABXProjects, your should redirect it to the HW2 folder in your repo. Copy the [code template](https://github.com/ndm736/ME433_2023/blob/main/main_template.c) over the main.c file. 

Bootloader information

At this point you can compile and program the PIC by 

When the PIC programs successfully, add code that does the following:
* initializes B4 as input and A4 as output that is initially off.
* in the infinite loop, if the value of B4 is pushed, turn on A4 for 0.5s, off for 0.5s, on for 0.5s, and off for 0.5s (so two one-second square wave blinks).  

**Upload your code to your repo, and take a video of your blinking LED, also showing the voltage on a multimeter, oscilloscope or an nScope trace that proves your LED is on for exactly 0.5s in the video.**  

Remember that the TRISx SFR controls whether a pin is an input (1) or an output (0). The PORTx SFR is read to determine if an input pin is on (1) or off (0). The LATx SFR sets whether an output pin is high (1) or low (0). The function _CP0_SET_COUNT(value) sets the value of the core timer, and _CP0_GET_COUNT() returns the value of the timer, which ticks at half the system clock (we are using 48MHz for sys clock). Typically a delay function sets the core timer to 0, then in a while loop gets the value of the core timer and compares it to the number of ticks necessary to wait the correct amount of time. Note that the MPLAB X IDE has autocompletion, so as you type something like "TRISBbits." the available bits appear! You can also right-click on a SFR or function and go to the definition, and the IDE will open up the file where it is defined. Very useful! 