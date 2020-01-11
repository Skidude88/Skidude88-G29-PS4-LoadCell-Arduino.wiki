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

Retrospectively examining the board.txt files, the id will have changed form 2341 to 2906.

I exhausted all avenues to try to install the driver but couldn't get windows 10 to play ball loading the driver from the SparkFun site.  

The arduino Pro Micro bootloader is available briefly (for 8 seconds) on a different Com port (com3) from a triggered reset. In the absence of a reset button on the Pro Micro, this is achieved by putting the RST pin to GND with a double tap. com3 then becomes available  (for 8 secs) visible in Window's device manager.

In the past I'd successfully managed to use this window, to compile and upload an empty sketch (anything more than an empty sketch and the 8 secs wasn't long enough) in the IDE software, which requires two resets....

The 1st reset to give you enough time to load up the sketch into the IDE software and have the bootloader com port (com3) be available to select, the 2nd reset to then quickly press CTRL-U (shortcut key) in the software, to compile and upload the sketch as quick as possible to the board. (IDE software has no ability to upload a pre compiled sketch)

Unfortunately this wouldn't work. I also tried compiling the file as a .hex and tried loading directly with avrdude, but got "unable to Sync" error.

avrdude.exe cmd line located at:
C:\Program Files (x86)\Arduino\hardware\tools\avr\bin

Command line used was:
avrdude.exe -p m32u4 -c arduino -P com3 -b 57600 -U flash:w:blanksketch.hex:i


It's at this point the USB connector came off the board.



To investigate using a 2nd Pro Micro as an ISP to program the "USBless" Pro Micro.

Useful links:

https://www.youtube.com/watch?v=7Rz9A9VbDx4

https://forum.arduino.cc/index.php?topic=199524.0

https://www.arduino.cc/en/tutorial/arduinoISP

