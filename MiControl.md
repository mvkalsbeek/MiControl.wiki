The MiControl library is a C# written class library for writing your own programs for controlling MiLight WiFi enabled light bulbs. The main class, `MiController` will interface directly with a MiLight WiFi controller on the local network to send commands to certain groups, or all linked MiLight light bulbs.

#Subjects#

###Using the MiControl library###
The MiControl library can be used by referencing the compiled _dll_ file or importing the project from the _MiControl_ folder and then adding `using MiControl;` to the top of the file in which you wish to use the library.

###Connecting to a MiLight controller###
Making a connection to a MiLigt controller is fairly easy by creating a new instance of the `MiController` class and supplying it with the IP-address of the MiLight WiFi controller.

     MiController controller = new MiController("192.168.0.123");

###Sending commands to one or all groups of MiLight's###
After creating an instance of the `MiController` class, sending commands is simple and intuitive by calling the controller class and the desired method of switching/changing. Documentation in the code should give you ample information about usage of methods.

Commands are built up according to the pattern `Command(group, options)`. For the group a value between 0 and 4 must be supplied. Value 1 to 4 are specific groups of lights, 0 targets all groups. 

There are different methods for RGBW and White MiLight light bulbs. Commands should be sent with a minimum interval of 50ms, even better 75ms to prevent commands being sent to fast and consequently not performed by the controller. Some examples:

***

**Switching all RGB lights linked to this controller 'on'.**

Sending a command is simple by calling the controller class and the desired method.

    controller.RGBSwitchOn(0);

**Switching RGB group 1 and 2 'on'.**

Programmatic execution of multiple commands should have an interval of at least 50ms to prevent commands being dropped by the controller.

    controller.RGBSwitchOn(1);
    Thread.Sleep(50);
    controller.RGBSwitchOn(2);`

**Changing the color of RGB group 3.**

Setting the color of a MiLight RGBW light bulb can be done by specifying the group and a `System.Drawing.Color` to set it to.

    controller.RGBSetColor(3, Color.Blue);

or

    controller.RGBSetColor(3, Color.FromArgb(0, 0, 255));

***