"BlocklyDuino for Behind the Wire" uses a Java Applet to capture the Arduino Code from Blockly and send it to the Arduino IDE for compilation and loading into the Arduino Board. Because this Applet creates source code files on the user computer it requires some security settings to be configured for it to work.


### Enable Java Applets in your browser
You will need to update the general security settings of Java in order for the Applet to run in your browser:

1. Go to the Java Control Panel (On Windows Click Start and then Configure Java)
2. Click on the Security tab
3. Check that the "Enable Java content in the browser" checkbox is ticked.
4. Click on the "Edit Site List" button
5. Click Add in the Exception Site List window anda dd the `file://C` drive.
   * Alternatively reduce the security level to "medium"


### Configure your Java security setting
You will need to edit the Java security policy in order for the Appley to be able to write files to the computer: 

1. Open a text editor with admin rights.
2. Open the `\<jre location\>\lib\security\java.policy` file 
 * `<jre location>` is usually `C:\Program Files\Java\XXX\jre` where `XXX` is a subfolder containing the latest version of Java.
3. Add the following function, where `<BlocklyDuino-BtW directory>` is the location of your BlocklyDuino-BtW folder:
```
// BlocklyDuino Applet permissions
grant codeBase "file:<BlocklyDuino-BtW directory>/-" {
	permission java.security.AllPermission;
};
```
Example:
```
// BlocklyDuino Applet permissions
grant codeBase "file:C:/BlocklyDuino-BtW/-" {
	permission java.security.AllPermission;
};
```
