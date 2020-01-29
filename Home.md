Welcome to the Skidude88-G29-PS4-LoadCell-Arduino wiki!

# Initial Shopping List:

* Arduino Pro Micro - Ideally 3.3v version. This project Initially used the 5v version board as a "proof of theory". Then a 5v Board with the USB broken off, running the sketch at 3.3v 8Khz - Approx £3 on Ebay (China)

* 'Bathroom Scales' style Load Cell(s)

* Load Cell Amplifier : HX711

4x Load Cells and HX711 Bundle, Approx £3 on Ebay (China)

# Further Requirements

* Low Pass Filter:

* 1x Resistor

* 1x Capacitor

or Instead of Low Pass filter

* MCP4725 - DAC board - Approx £2 on Ebay (China)

For single load cell configuration:

* 2x 1k resistors

# Other Project Requirements

* A Mate with a 3D printer (& beers for them)

* CAD design - see main GeekyDeaks project https://github.com/GeekyDeaks/g29-load-cell.

# HX711 Load cell amplifier

![HX711](https://github.com/Skidude88/Skidude88-G29-PS4-LoadCell-Arduino/blob/master/img/HX711.JPG)

**Input Pins (from Load Cells):**

E+ (Excite +)

E- (Excite -)

A+ (Amplifier/Output + Channel A)

A- (Amplifier/Output - Channel A)

B+ (Amplifier/Output + Channel B) - Not used for this project

B- (Amplifier/Output - Channel B) - Not used for this project

**Output Pins:**

SCK - Clock

DAT - Data

**Other:**

Vcc/Gnd - Power/Ground

The HX711 board can run at either 10Hz (By default) or 80Hz. Some boards have a select jumper to solder/break track to change the Freq. To achieve 80Hz without this selector (on cheaper version boards) the Rate pin requires +v. Cut the track directly next to pin15 "Rate" (Some forum posts needlessly go to the trouble of lifting pin15 off the board!) and then solder pin15 to pin16 (Vcc) directly above. 



# Software
Arduino IDE (Desktop) v1.8.10
https://www.arduino.cc/en/main/software

# Dual Load Cells

Initially 2x 3 wire load cells were used, each being half of a Wheatstone Bridge

See CAD "Dual_Holder" & "Dual_Spacer" by GeekyDeaks.

LoadCell#1 - White wire, Connect to LoadCell#2 - Black wire

LoadCell#2 - White wire, Connect to LoadCell#1 - Black wire

These are E+ & E-

Then the remaining 2x red wires are A+ & A-

The HX711 has two channels, A & B, this project is using A, so connect to A+ & A-

Note for the Arduino sketch file: 

The hx711.h library file details the .begin command having a gain parameter. If not specified, a default of 128 is used : Channel A

	  	// Initialize library with data output pin, clock input pin and gain factor.
		// Channel selection is made by passing the appropriate gain:
		// - With a gain factor of 64 or 128, channel A is selected
		// - With a gain factor of 32, channel B is selected
		// The library default is "128" (Channel A).
		void begin(byte dout, byte pd_sck, byte gain = 128);
		
If the load cell doesn't perform as expected, switch around either: A+ with A- (red wires) or E+ with E-. (Either option is doing the same thing).		

Useful Info:

https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide?_ga=2.166487294.1982490767.1578266625-357928328.1568243893


https://www.instructables.com/id/How-to-Interface-HX711-Balance-Module-With-Load-Ce/


# Single Load Cell

One of the 3 wire load cells has been replaced by 2x 1K resistors to complete the 2nd half of the Wheatstone Bridge.

See CAD "Single_Holder" by GeekyDeaks.

Useful Info: Step 2 on the link below shows the relevant connections between the remaining loadcell and resistors.

https://www.instructables.com/id/Tutorial-to-Interface-HX711-With-Load-Cell-Straigh/



# Logitech G29 Pedal (more details on GeekyDeaks project site)

Pedal off = 3.1v

Pedal 100% = 1.9v


Supplying PWM signal direct to the G29 (pin9) from the Pro Micro didn't work, so a  basic passive low pass filer was added.
Consisting of :

1x 2.2uF Capacitor
&
1x 4.7k resistor

The pedal then operated OK and is usable. However, visually, it is noted that there is flicker on the brake pedal travel. This is work in progress to improve/resolve. Will investigate the use of a DAC board (MCP4725) in place of the Low pass filter or running the PWM Timer frequency faster or changing the LPF component values.

Useful info:

https://provideyourown.com/2011/analogwrite-convert-pwm-to-voltage/

# Arduino Pro Micro 5v 16MHz - Atmega32u4 AVR chip

Requires USB power,so useful to have a PC close to Pedals for (programming and power)

Use any of the Data pins to receive the HX711 CLK and Data signals (any two of the 18 "Blue" pins on link below). Originally in this project pin15 was used for Data, pin14 for CLK.

https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide/hardware-overview-pro-micro

The get_value data received from the HX711 to pin15, when pressing down really hard on the Load cell(s) is the magnitude of 1,000,000. To make thing easier and arbitrary scalar of 1100 was used.

Use any of the 5x PWM pins to output the PWM "voltage" out to the low pass filter (any of the 5 "red tick" pins on the link above). Originally this project used pin10 & timer1.

It was determined that PWM(255) wasn't 5v,it was 4.7v (Pro Micro Voltage drop due to onboard circuitry). This resulted in calculations being base as 

3.1v - PWM(163) - 0% Brake Pedal

1.9v - PWM(103) - 100% Brake Pedal

With a 3.3v supply (from G29 Pedal) figures will be around:

PWM(240) = 3.1v

PWM(147) = 1.9v

Note: be careful of the USB connector, Unfortunately it doesn't take much to knock it off.

# Running the 5v 16MHz Pro Micro at 3.3v 8MHz. so the project can be powered by the G29 wheel.......

Atmega32u4 Datasheet:

_6.2.1Default Clock Source ATmega16U4 and ATmega32U4The device is shipped with Low Power Crystal Oscillator (8.0 - 16MHz) enabled and with the fuse CKDIV8 programmed, resulting in 1.0MHz system clock with an 8MHz crystal. See Table 28-5 on page 355 for an overview of the default Clock Selection Fuse setting._

This equates to the 32u4 lfuses, by default, being set to 0x5E.

The Arduino Pro Micro boards have their own 16MHz oscillator, so as far as the 32u4 is concerned it's oscillator is external.

Online fuse calculators detail 0xff to be "ext Oscillator, 8MHz , startup 16k +65ms" , from the datasheet...

lfuse 0xff:

CKSEL0:3 is 1111 - low power crystal oscillator. (SKSEL1:3 is 111 = freq range 8 - 16MHz)

SUT0:1 is 11 (with cksel0 1) - crystal oscillating, slow rising power

CKOUT is 1 - Clock Out/routed - off.

CKDIV8 is 1 - Divide clock by 8 off.


# Running the 5v Board @ 3.3v

Create a new Menu Option in the Board.txt file (default location: C:\Program Files (x86)\Arduino\hardware\arduino\avr)

Code to Append is in Github repository code folder.

**Fuses set as:**

lfuse : changed from  0xff -> 0x7f (CKDiv8 set active - a Safe Bootloader Clock for running at 3.3v will now be 16/8 = 2MHz instead of 16Mhz)

hfuse : No change (0xd8)

xfuse : Changed from 0xcb -> 0xfe (Brown Out Detect - BOD - set to 2v from 2.6v)

unlock : No change (0x3f)

lock : No change (0x2f)

**Also specify:**

f_cpu = 8000000L

These menu settings should set the "bootloader" speeds for the lower 3.3 voltage @  8Mhz and specify the "compiler/cpu speed"

The board, once booted, is still running at 16MHz (fuses only specify the bootload settings). So in the Sketch , set the boards freq to be 8Mhz with the following :

in the sketch header

`#include <avr/power.h>`

and putting in setup() : 

`//Div_2 - 16MHz /2 = 8Mhz`

`clock_prescale_set(clock_div_2);`

Note: Changing the F_CPU from 16000000L will knock out the USB port (if one is still present!)

I used a 2nd Pro Micro (running at 5v  with a USB port) to develop the sketch code and then use it as an ISP to upload the 3.3v Code to the Board that doesn't have a USB port.


## TESTING with 5v Board at 16MHZ as USB still required for monitoring\development.

With just pedals connected up to the HX711 and Pro Micro, the lpf (at pedal rest/off), is kicking out 3.1v due to analogWrite(168). 

Previously, running with two load cells and a lpf - there were no issues, other than flicker of the brake application.

The sketch code, after arbitrary scaling was applied was reading, from the hx711, on full brake, around 700-900 (before being inverted).

Now, with one load cell and the same sketch and scaling, the hx711 is now reading 1000-1500 (before being inverted) with the same\similar force as before being applied. The Sketch has been modified to accommodate this and with a multi-meter hooked up a range from 3.1v-1.9v can be seen.

# Resolving Brake Flicker from LPF

GeekyDeaks ran a quick PWM test using the LPF Capacitor and Resistor on a Scope, and determined that it was doing naff all at 490Hz (timer1 freq), but just enough for the Playstation to accept as a voltage. Both images below running at a PW duty cycle of 66% (168/255).

![490Hz PWM](https://github.com/Skidude88/Skidude88-G29-PS4-LoadCell-Arduino/blob/master/img/pwm%20490.jpg)


Resolve the flicker by either increasing the Timer1 frequency from  490Hz to something considerably higher, or change the LPF component values.

![15Khz PWM](https://github.com/Skidude88/Skidude88-G29-PS4-LoadCell-Arduino/blob/master/img/pwm%2015khz.jpg)

ATMega 32u4 data sheet specifies the following: _16-bit Timers/Counters (Timer/Counter1 and Timer/Counter3)_

By default the init cmd sets the Timer1 Prescalar to div 64. This was determined by examining the **hardware/arduino/avr/cores/arduino/wiring.c** library code.

So timer1 default PWM freq (@16MHZ) = 16000000/64/512 = 489Hz.

512 = 2x256 (up and down counter for phase correct PWM)

Setting No prescalar (div 1): timer1 PWM @ f_CPU 16MHz = 32KHz (16000000/1/512) or at  f_CPU 8MHz = 15.6KHz (8000000/1/512)
  
`TCCR1B = (TCCR1B & 0b11111000) | 0b00000001;`

The above MASKS off the 5 MSB's of TCCR1B , clears the lowest 3 LSB's (0b11111000) using the & (AND) and then sets the LSB#1 0b00000001 using |(or). With 0bxxxxx001 being div1: no prescalar. 0bxxxxx010 would set a div8 prescalar

Further testing below shows increased output voltage for higher Timer1 PWM frequency Using 4.7v supply, with output on Pin9.

PWM value_______490hz _______32Khz

127________________2.34v________?

150________________2.76v________3.11v              

168________________3.10v________3.59v 

190________________3.50v________4v

225________________4.15v________4.46v


Setting the PWM clock to 32Khz to overcome the brake flicker, has changed the PWM(168) lpf voltage from 3.1v @ 490hz to 3.56v

With the same duty cycle 65.88% (168/255) didn't expect an average voltage change due to a change in timer frequency.

Trying a slower 7.8KHz freq rather than 32KHz for timer1:

Set prescalar to div 8, Fast PWM: Timer1 @ 16MHz = 7.8KHz (16000000/8/256) or at 8MHz = 3.9KHz (8000000/8/256). 

FAST PWM only counts one way (256). Therefore it's twice as fast as for Phase Correct PWM with the same prescalar.


`  TCCR1B = (TCCR1B & 0b11100000) | 0b00001010; // Set 01010 (<LSB)`

`  TCCR1A = (TCCR1A & 0b11111100) | 0b00000001;   //Set 01 (<LSB)`

Output for PWM(168) = 3.52v - Still higher than the expected\required 3.1v

From the Scope images above, it can be seen that the RMS value varies from the Average Volt (Vdc) - this accounts for the different voltage output for the same Duty Cycle at different PWM Timer Frequencies. The Sketch Formula could be modified to take the timer frequency into consideration.


https://playground.arduino.cc/Main/TimerPWMCheatsheet/

http://medesign.seas.upenn.edu/index.php/Guides/MaEvArM-timer1


# MCP4725 DAC Board - Success!!!

![MCP4725 DAC](https://github.com/Skidude88/Skidude88-G29-PS4-LoadCell-Arduino/blob/master/img/MCP4725.JPG)

Whilst trying to resolve the LPF issues with PWM running at a higher frequency the DAC board arrived.

Using this in place of the LPF has had a successful outcome after some slight reconfiguring of the Sketch code.

The DAC board is ran using the I2C protocal as a single Slave device. The DAC purchased, by default is set as single Slave device giving it and I2C address of 0x60.

DAC

Pin1  - OUT (Analogue Output)

Pin2 - GND

Pin3 - SCL

Pin4 - SDA

Pin5 - VCC

Pin6 - GND

Connecting up to the Pro Micro Requires Straight through connecting of SCL-SCL and SDA-SDA.

These are on the Pro Micro as Pin2 - SDA & Pin3 - SCL.

The Pro Micro requires library Wire.h for the I2C controls

`#include <Wire.h>`

The DACs address is setup with

`#define MCP4725_ADDR 0x60`

The pedal output code was changed from using PWM which was 256 intervals, to I2C  with 4096 (12bit) for the DAC Intervals.

For Reference with 4.7v supply 

3.1v - 2703

1.9v - 1638

or with a 3.3v supply:

3.1v - 3848

1.9v - 2358



3 Bytes are required to write the value the DAC is to output as a voltage. A 3 byte Array is configured in the Sketch header.

`byte buffer[3]`

In the sketch loop section the 1st Byte (control byte) is configured so the DAC is in "write only" mode : 010

`buffer[0] = 0xb01000000`

The main loop code calculates the brake% voltage as before (using 4096 as the resolution rather than PWM's 256) 

The DAC Value to be output is added to buffer[1] and buffer[2] as follows:

`buffer[1] = dacValue >> 4  //Sets the most significant bit values`

`buffer[2] = dacValue << 4  //Sets the least significant bit values`

The buffer array is then sent to the DAC with:

`Wire.beginTransmission(MCP4725_ADDR);`

`Wire.write(buffer[0]); //Sends the control byte to I2C`

`Wire.write(buffer[1]); //Sends the MSB to IC2`

`Wire.write(buffer[2]); // Sends the LSB to IC2`

`Wire.endTransmission; `

The MCP4725 can run at 100Kbps/KHz (by default) or 400Kbps/KHz. 

Running at 100 seems to be OK in GTS.

Sketch code has now been modified, after determining that the internal Pedal rod wasn't set right and the top nut was hitting the top of the 3D Printed cylinder, preventing the rod fully pushing down on the Load cell. By effectively making the rod longer, the load cell & HX711 now output values in the range of 1650000, which with the arbitrary scaling of 1100,the sketch code is now working up to a max value of -1500 rather the -120 that had previously been for the single cell setup and -750 for the original dual cell setup.

![Schematic](https://github.com/Skidude88/Skidude88-G29-PS4-LoadCell-Arduino/blob/master/img/ProMicro-HX711-MCP4725DAC-Single.png)

![Project Board](https://github.com/Skidude88/Skidude88-G29-PS4-LoadCell-Arduino/blob/master/img/Project%20Board%20b.jpg)

![Project Board with Master IPS and Slave Pro Micros](https://github.com/Skidude88/Skidude88-G29-PS4-LoadCell-Arduino/blob/master/img/Project%20Board%20with%20IPS%20a.jpg)

## Running Logitech G29 Pedal with Just Brake and Throttle Pedals
![Digital DIY Load Cell](https://github.com/Skidude88/Skidude88-G29-PS4-LoadCell-Arduino/blob/master/img/Pedal%20Digital%20s.jpg)


Useful info:
https://learn.sparkfun.com/tutorials/mcp4725-digital-to-analog-converter-hookup-guide/all

# Useful Links:

https://embedds.com/all-you-need-to-know-about-avr-fuses/

http://www.martyncurrey.com/arduino-atmega-328p-fuse-settings/

http://www.engbedded.com/fusecalc/

