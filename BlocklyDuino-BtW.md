## Learning to code with Arduino and Blocklyduino for Behind the Wire

"BlocklyDuino for Behind the Wire" is based on [BlocklyDuino][1], a web-based visual programming editor for Arduino. Together with the kit and exercises from [Behind the Wire][2] it teaches the basic principles of programming.


### Required software
You will need:

* [Arduino IDE][3] version 1.5 or later
* [Firefox][4]
* Java

[Python][5] would be recommended if you'd like to use to use Chrome instead of firefox, but otherwise Python is not a requirement.


### Configuration to be able to load a program into the Arduino
Follow the [Getting Started Guide][6] from the official web site to install Arduino IDE and load a simple program to the target Arduino board (the Blink example from the menu `File/Examples/01.Basics/Blink` is a good test). This is required because "BlocklyDuino for Behind the Wire" will use the options last selected in the IDE.

Follow the [Configure Java to run the Applet][7] instructions to enable the local Java applet to run in a browser.

Launch "BlocklyDuino for Behind the Wire" by: Executing the `launch.py` Python script, OR, opening the `blockly\apps\btw\index.html` page in Firefox.

On the web page that has just been opened:

1. Click on the "Settings" button, a small text field and a button will appear directly above it.
2. Click on the "Set Location" button, a file browser window will open.
3. Locate and select the `arduino.exe` file from the Arduino IDE.
4. Click on the "Load to Arduino" button (left to "Settings").

At this point, whatever program you have in the Blockly application will be converted to Arduino code and uploaded to the Arduino board.


### Behind the Wire Examples
Examples that use the Behind the Wire kit can be found in the [Behind the Wire repository][2], specifically in the [visual programming folder][8].


### For developers

* [How to create new BlocklyDuino Blocks][9]


[1]: https://github.com/gasolin/BlocklyDuino/
[2]: https://github.com/carlosperate/BehindTheWire
[3]: http://arduino.cc/en/main/software
[4]: https://www.mozilla.org/en-GB/firefox/new/
[5]: https://www.python.org/download/releases/2.7/
[6]: http://arduino.cc/en/Guide/HomePage
[7]: https://github.com/carlosperate/BehindTheWire/wiki/BlocklyDuino-BtW:-Configure-Java-to-run-the-Applet
[8]: https://github.com/carlosperate/BehindTheWire/tree/master/visual_programming
[9]: https://github.com/carlosperate/BehindTheWire/wiki/BlocklyDuino-BtW:-Create-New-Blocks
