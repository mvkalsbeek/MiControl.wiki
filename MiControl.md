The MiControl library is a C# written class library for writing your own programs for controlling MiLight WiFi enabled light bulbs. The main class, `MiController` will interface directly with a MiLight WiFi controller on the local network to send commands to certain groups, or all linked MiLight light bulbs.

## Using the MiControl library

The MiControl library can be used by referencing the compiled _dll_ file or importing the project from the _MiControl_ folder and then adding `using MiControl;` to the top of the file in which you wish to use the library.

## Connecting to a MiLight controller
Making a connection to a MiLigt controller is fairly easy by creating a new instance of the [[MiController]] class and supplying it with the IP-address of the MiLight WiFi controller.

     // Create an instance of the MiController class for
     // the controller connected to 192.168.0.123
     MiController controller = new MiController("192.168.0.123");

If you're not sure on which IP address your MiLight WiFi controller(s) are located, there is a static method available for finding controllers on the local network.

    // Discover controllers on the local network
    // Returns a List<MiController> with MiController instances
    var controllers = MiController.Discover();

## Sending commands to MiLight light bulbs

After creating an instance of the `MiController` class, sending commands is simple and intuitive by calling the controller class and the desired method of switching/changing. Documentation in the code should give you ample information about usage of methods.

Commands are built up according to the pattern `Command(group, options)`. For the group a value between 0 and 4 must be supplied. Value 1 to 4 are specific groups of lights, 0 targets all groups. 

There are different methods for RGBW and White MiLight light bulbs. Commands should be sent with a minimum interval of 50ms, even better 75ms to prevent commands being sent to fast and consequently not performed by the controller. Some examples:

### Switching all RGB lights linked to this controller 'on'

Sending a command is simple by calling the controller class and the desired method.

    // Turn on all lights (group 0)
    controller.RGBSwitchOn(0);

### Switching RGB group 1 and 2 'on'

Programmatic execution of multiple commands has an interval of  50ms to prevent commands being dropped by the controller. This `Thread.Sleep(50)` statement is handled in the `MiController` class. When sending lots of commands, a `BackgroundWorker` or other form of multithreading/tasking is advised to prevent the main thread from halting and becoming unresponsive.

    // Turn on group 1 and 2 on
    controller.RGBSwitchOn(1);
    controller.RGBSwitchOn(2);

Alternatively, by setting the `AutoDelay` property of the `MiController` class to `false`, the 50ms delay is prevented and you can implement your own way of keeping some time between commands.

    // Switch off the 50ms delay (switch to manual mode)
    controller.AutoDelay = false;
    
    // Turn on group 1 and 2 on
    controller.RGBSwitchOn(1);
    Thread.Sleep(100);
    controller.RGBSwitchOn(2);

### Switch RGB group 4 on and set brightness

Switching on a group (or all groups) of lights and setting the desired brightness can be done in one command.

    // Switch on group 4 and set brightness to 50%
    controller.RGBSwitchOn(4, 50);

### Set the hue of RGB group 2

The color of a MiLight can be set by giving a hue (0 - 360 degrees) for a specific group.

    // Set the color of group 2 to green
    controller.RGBSetHue(2, 120.0);

### Changing the color of RGB group 3

Setting the color of a MiLight RGBW light bulb can be done by passing the group and a `System.Drawing.Color` to set it to. This method will also change the bulb(s) to white light if the color is very dull (saturation below 15%) or very dark (brightness/value below 15%). It also adjust the brightness of the light to match the given color's intensity.

    // Set the color for group 3 to mint cream, very bright color
    // with low saturation, will produce white light.
    controller.RGBSetColor(3, Color.MintCream);

or

    controller.RGBSetColor(3, Color.FromArgb(245, 255, 250));

### Set the brightness for all RGB lights

The brightness of the bulbs can be set by providing a percentage (value between 0 and 100) for a specified group. The percentage is translated to one of twenty-five steps.

    // Set brightness for all lights (group 0) to 50%
    controller.RGBSetBrightness(0, 50);