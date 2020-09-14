Whilst investigating bootloaders and trying to determine how to run a 5v 16MHz Pro Micro at 3.3v 8MHz, I noticed that the SparkFun "Hookup Guide" details a caution to selecting the correct board version (5v or 3.3v) when uploading a sketch.

I'd been using the Pro Micro as Leonardo board when uploading sketches, which is just a 5v version.

The SparkFun boards are made available in the board list by the inclusion of: 
https://raw.githubusercontent.com/sparkfun/Arduino_Boards/master/IDE_Board_Manager/package_sparkfun_index.json

in the Arduino IDE software > Preferences > "Additional boards manager".  

The default boards available when installing the Arduino IDE software are from a config file "boards.txt" located (windows 10) :
Program Files (x86)\Arduino\hardware\arduino\avr 

The imported, additional, "SparkFun" boards config file is an additional "boards.txt" located :
:\Users\<user name>\AppData\Local\Arduino15\packages\SparkFun\hardware\avr\1.1.12

From examining these config files, it became apparent that the IDE software is just using avrdude command line in the background.

In the IDE software, using the newly included SparkFun "Pro Micro 5v" as the board to upload a sketch, the Sketch uploaded OK , the Pro Micro restarted and the sketch ran OK, But!!!!..

The device id changed. The device\com port (com4) was no longer available in Windows 10 and requires the SparkFun Pro Micro Windows 10 USB driver to be installed.

Retrospectively examining the boards.txt files, the id will have changed form 2341 to 2906.

I exhausted all avenues to try to install the driver but couldn't get windows 10 to play ball loading the driver from the SparkFun site.  

The arduino Pro Micro bootloader is available briefly (for 8 seconds) on a different Com port (com3) from a triggered reset. In the absence of a reset button on the Pro Micro, this is achieved by putting the RST pin to GND with a double tap. com3 then becomes available  (for 8 secs) visible in Window's device manager.

In the past I'd successfully managed to use this time window, to compile and upload an empty sketch (anything more than an empty sketch and the 8 secs wasn't long enough) in the IDE software, which requires two resets....

The 1st reset to give you enough time to load up the sketch into the IDE software and have the bootloader com port (com3) be available to select, the 2nd reset to then quickly press CTRL-U (shortcut key) in the software, to compile and upload the sketch as quick as possible to the board. (IDE software has no ability to upload a pre compiled sketch)

Unfortunately this wouldn't work. I also tried compiling the file as a .hex and tried loading directly with avrdude, but got "unable to Sync" error.

avrdude.exe cmd line located at:
C:\Program Files (x86)\Arduino\hardware\tools\avr\bin

Command line used was:
avrdude.exe -p m32u4 -c arduino -P com3 -b 57600 -U flash:w:blanksketch.hex:i

The following successfully uploaded a previously compiled sketch after cocking up the upload again with an incorrect board selection. Doing a reset and pressig return with the line typed out takes about 2secs to upload
 
`avrdude.exe –C avrdude.conf -v –p atmega32u4 –c avr109 –P COM3 –b 57600 -D –U flash:w:sketch_EMPTY.hex:i`

(Having put the hex file in the avrdude bin directory)


It's at this point the USB connector came off the board.

# Googling "Broken USB Arduino" - it appears I'm not alone. 

It's possible to use a USB-TTL UART to act as the USB interface. I have a CP2102 left over from a previous GIMX project.
This "could" just simply be a case of connecting the two boards TX & RX (as a crossover), +V & Gnd. 


After trying this, I believe this is only possible on none u32u4 Arduinos, by keeping reset button down (or in its absence manually ground the boards RST pin) until IDE/AVRDude looks for the com port to upload.

I tried this many times, trying to hit the upload sweet spot without success. Googling suggests this is due to the way the 32u uploads the bootloader via its onboard USB (when the connector is still present!).

# Using a 2nd Pro Micro as an ISP (In System Programmer) to program a "Slave" Pro Micro.
The IDE software has an Example ArduinoISP sketch.

Pins required are straight connector between boards - 

14 - MISO

15 - SCLK

16 - MOSI


then on the Master (ISP Pro) connect pin10 to the Slave (Pro to be programmed) RST pin.

Unfortunately I was already using pins 14,15 for connectivity to the hx711 and 10 as the PWM output, so these have now been reconfigure to pins 0 & 1 for the HX711 and 9 for the PWM output.

My SIM pedal sketch was modified and tested 1st to check it's correct before using the board as an ISP, everything worked ok.

The "Arduino ISP" sketch needs a few tweaks.

**Uncomment :**

``#define USE_OLD_STYLE_WIRING``

**and replace UNO pins....**

``//#define PIN_MOSI	11``

``//#define PIN_MISO	12``

``//#define PIN_SCK	13``

**with PRO MICRO pins....**

``#define PIN_MOSI  16``

``#define PIN_MISO  14``

``#define PIN_SCK   15``


RESET is left as default (pin 10)

Upload the modified ISP sketch to the "Master" ISP Pro Micro board.

A new "Programmer" menu option is required as a fudge, as the ArduinoISP Programmer option uses 'avrisp' as the -c (programmer) switch for avrdude, which will not work uploading a sketch to the 32u4 chip (you'll just get sync errors).

Load up the programmers.txt file located C:\Program Files (x86)\Arduino\hardware\arduino\avr

**And append with:**

`arduinoasispatmega32u4.name=Arduino as ISP (ATmega32U4)`

`arduinoasispatmega32u4.communication=serial`

`arduinoasispatmega32u4.protocol=arduino`

`arduinoasispatmega32u4.speed=19200`

`arduinoasispatmega32u4.program.protocol=arduino`

`arduinoasispatmega32u4.program.speed=19200`

`arduinoasispatmega32u4.program.tool=avrdude`

`arduinoasispatmega32u4.program.extra_params=-P{serial.port} -b{program.speed}`


Reload the IDE software, now in Tools > Programmer : "Arduino as ISP (ATmega32U4)" should be a new menu option available to select.

1-Load up the sketch to be programmed into to the "Slave" Pro Micro board.

2-Make sure the correct Slave target "Board" type is selected , in my case the same as the Master (Pro Micro/Arduino Leonardo).

3-Instead of selecting "Upload", select "Upload Using Programmer"
This builds the following avrdude cmdline

`C:\Program Files (x86)\Arduino\hardware\tools\avr/bin/avrdude -CC:\Program Files (x86)\Arduino\hardware\tools\avr/etc/avrdude.conf -v -patmega32u4 -carduino -PCOM4 -b19200 -Uflash:w:C:\Program Files (x86)\Arduino\hardware\arduino\avr/bootloaders/caterina/Caterina-Leonardo.hex:i -Ulock:w:0x2F:m `

Once loaded and the Slave board reset (as Master pin10 sent "reset" to Slave RST pin), TX and RX LED's are on solid!  Yet running the same sketch on the Master board doesn't do this. However checking the pwm output on Pin9, v = 3.1v, so the board & program are working.

I've since added to the sketch setup()

`TXLED0;`

`RXLED0;`

To switch the LEDs off.

I'm wondering if this is something to do with the slave no longer having a bootloader.... When a program is loaded via ISP there is no bootloader (useful if you need a bit more mem to program)

https://www.instructables.com/id/Overview-the-Arduino-sketch-uploading-process-and-/

To restore the Slave back to having a bootloader you can wipe the loaded program. With the Master board running as an ISP, select the "Burn Bootloader" option in Tools.  It's worth noting that running "Burn Bootloader" to the Pro Micro whilst running normally (ie not as an ISP) doesn't do anything, it doesn't write a bootloader to the directly connected board. If you run in verbose mode, you'll see the "burn" eventually time out and error. 





 

Other Useful links:

https://github.com/arduino/Arduino/issues/1182

https://www.youtube.com/watch?v=7Rz9A9VbDx4

https://forum.arduino.cc/index.php?topic=199524.0

https://www.arduino.cc/en/tutorial/arduinoISP

