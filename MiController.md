# MiController

The `MiController` is the main class of the MiControl library and allows you to connect and send commands to a MiLight WiFi controller.

## Properties

| Property    | Get | Set | Description |
|-------------|-----|-----|-------------|
| AutoDelay | X | X | Determines whether there should be an automatic 50ms delay between commands. Default is set to 'true'.|
| IP | X | | Returns the IP address of the MiLight WiFi controller.

## Methods

| Method | Parameter(s) | Description |
|--------|--------------|-------------|
| `static` Discover | | Discovers MiLight WiFi controllers on the local network. Returns a `List<MiController>`. |
| RGBSwitchOn | `int` group | Switches one (1-4) or all (0) groups of RGBW light bulbs 'on'. |
| RGBSwitchOff | `int` group | Switches one (1-4) or all (0) groups of RGBW light bulbs 'off'. |
| RGBSwitchWhite | `int` group | Switches one (1-4) or all (0) groups of RGBW light bulbs to white. |
| RGBSetBrightness | `int` group, `int` percentage | Switches one (1-4) or all (0) groups of RGBW light bulbs to a given percentage (0% - 100%) of brightness. Is translated to one of 19 steps of brightness. |
| RGBSetHue | `int` group, `float` hue | Switches one (1-4) or all (0) groups of RGBW light bulbs to a given Hue (0.0 - 360.0 degrees). |
| RGBSetColor | `int` group, `Color` color | Switches one (1-4) or all (0) groups of RGBW light bulbs to a given `System.Drawing.Color`. Also sets the brightness or switches to white light. Explained [[here|MiControl#changing-the-color-of-rgb-group-3]] |

## Usage

Construct a new instance of the `MiController` class by passing it the IP address of the MiLight WiFi controller to communicate with.

    var controller = new MiController("192.168.0.123");

Or find the MiLight WiFi controllers on your local network with:

    var controllers = MiController.Discover();

Commands can then be sent as such:

    controller.RGBSwitchOn(0);

For more examples, see the [[MiControl|MiControl]] page.