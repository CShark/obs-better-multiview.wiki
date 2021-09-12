The KNX plugin allows you to control devices on your home automation bus system. The plugin requires a working KNX/IP interface on your network.

# Global Settings
You can configure the plugin in either tunneling or routing mode. Depending on the mode you'll only have to set the information for the remote interface or also a local endpoint for tunneling. Routing mode should suffice in most cases.

![KNX config](https://github.com/CShark/obs-stream-deck/blob/1c3a746621eb4e0ca398ca765fa3c75e1ec192c0/Assets/KnxConfig.jpg)

As the bus has no way of enumerating all available groups, you'll have to define the available groups yourself. You'll need to set the group address and the datapoint type as well as a recognizable name. Currently only the datapoint types 1.* and 5.* are supported.

![KNX Groups](https://github.com/CShark/obs-stream-deck/blob/master/Assets/KnxGroups.jpg)

# Slot Settings
In the slot config you can add a group to your slot. A knx group supports two actions, one on activating the scene and one when it gets deactivated. A red icon means that nothing will be done, green means that the action will be executed. To disable an action, just click on the little arrow beside it.

![KNX slot config](https://github.com/CShark/obs-stream-deck/blob/master/Assets/KnxSlot.jpg)