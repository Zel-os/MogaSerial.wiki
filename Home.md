##Troubleshooting
After installing drivers and connecting with MogaSerial, you can verify that it's working by checking the joystick control panel in Windows.  The easiest way to bring this up is to press `Win-R` and type `joy.cpl`.  With vJoy, the controller is called "vJoy Device" and with SCP the controller is "Controller (XBOX 360 For Windows)".  Click properties for the relevant entry and you should be able to see the controller inputs reflected onscreen.

If something is missing in vJoy, make sure you've configured it properly inside the vJoyConfig program.  It should look something like [this picture](http://i.stack.imgur.com/mZjfW.png).

If you're using x360ce, be sure to triple-check the configuration settings within that program.  It can be difficult to set up properly.  If you can see all the inputs from your Moga within the x360ce.exe config program, MogaSerial is working, and the issue is somewhere else.

I'm afraid I can't provide game support.  Most likely I won't own what you're playing.


####Bluetooth issues
Winsock error 10108 means one of two things.  Either no Bluetooth device was found, or MogaSerial couldn't talk to the Bluetooth driver installed on your computer.  

Windows 7 might have some issue with Bluetooth 4.0 adapters and third-party drivers.  MogaSerial uses the Windows Bluetooth API, which requires that a Microsoft-supported Bluetooth driver be installed.  If you see "Microsoft Bluetooth Enumerator" in the system Device Manager, you should be okay.  If not, try installing a Microsoft-generic driver for your adapter.


####How to understand the Debug output in MogaSerial
If your Moga connects but something still isn't working, you can enable the debug toggle within MogaSerial to verify that your controller hardware is functioning properly.  This displays the raw serial messages the controller sends to the PC in hexadecimal, and everything done on the controller will cause a change in these messages.  
A typical message looks like this:  `7a 0e 66 01 04 20 00 7f 00 00 00 ff 10 a4 `  
It means the following:
  - `7a` - message header.  Always this.
  - `0e` - message length.  Always this or 0c.  (14 or 12)
  - `66` - message type.  Can be a few different things.
  - `01` - controller id.  1-4.
  - `04 20 00 7f 00 00 00 ff` - the data we care about.
  - `10 a4` - identifier and checksum.  Used for validation.

The data we care about contains 8 bits, or 8 two-digit hex codes.  (6 in vJoy button-trigger mode)  Buttons add together to give a value.  For example, `08 + 02 = 0a`, as `a` means ten in hex.
  - Bit 1
    - `10` - start
    - `20` - select
    - `40` - L1 / left shoulder
    - `80` - R1 / right shoulder
    - `01` - Y button
    - `02` - B button
    - `04` - A button
    - `08` - X button
  - Bit 2
    - `10` - L2 / left shoulder (digital)
    - `20` - R2 / right shoulder (digital)
    - `40` - L3 / left thumbstick
    - `80` - R3 / right thumbstick
    - `01` - D-Pad Up
    - `02` - D-Pad Down
    - `04` - D-Pad Left
    - `08` - D-Pad Right
  - Bit 3
    - Left stick X axis
  - Bit 4
    - Left stick Y axis
  - Bit 5
    - Right stick X axis
  - Bit 6
    - Right stick Y axis
  - Bit 7
    - Left trigger axis (analog)
  - Bit 8
    - Right trigger axis (analog)  

So in the example message, button A is pressed, the left thumbstick is fully up, and the right trigger is fully pressed.  
If a control on the Moga causes nothing to happen, the device is very likely damaged, unfortunately.  
If any of these are ***different***, then your Moga behaves differently from mine, and you should let me know which Moga you have, what region you bought it, and what codes have changed.