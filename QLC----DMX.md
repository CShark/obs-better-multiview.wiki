The QLC+ plugin allows you to control DMX devices in your scenes.

The QLC+ plugin requires a working instance of QLC+ somewhere on the network. The QLC+ instance has to be started with the `-w` parameter to enable the web interface.

# Global Settings
Pretty standard stuff, just enter the IP and port where QLC is running. The list of available scenes, functions and widgets is loaded once when the plugin is enabled. To reload the list, disable then re-enable the plugin.

![QLC+ Config](https://github.com/CShark/obs-stream-deck/blob/master/Assets/QlcConfig.jpg)

# Slot Settings
The plugin supports triggering functions and widgets in QLC+, functions are denoted by the little square boxes while widgets from the virtual console have the two buttons and a slider next to them. The Value next to the function name is the value to which the scene will be set when the slot is activated.

All functions only support two states, `on` and `off` (0 or anything but 0) while widgets support more control depending on the widget type. Buttons behave just as functions do, allowing only two values. Faders allow you to set the whole range of possible values between 0 (off) and 255 (full).

When a slot is deactivated, all associated scenes and widgets will be set to zero, except when they are used in the next scene.

![QLC+ Slot config](https://github.com/CShark/obs-stream-deck/blob/master/Assets/QlcSlot.jpg)