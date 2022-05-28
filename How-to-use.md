# Main Window
When you start the app, you will be presented with the overview window.
![Main Window](https://github.com/CShark/obs-stream-deck/blob/master/Assets/MainWindow.jpg)

On the left side is the configuration and status of the plugins and OBS connection. The status of the plugin is color coded and you can hover over the status color to get a short message depending on the status:
* Gray: Plugin not running
* Red: Plugin faulted, needs to be relaunched
* Yellow: Warning
* Green: Plugin loaded and running

![Plugin Status](https://github.com/CShark/obs-stream-deck/blob/master/Assets/PluginStatus.jpg)

On the right side is the remaining configuration options. You can set the monitor on which the overlay will be launched and show the overlay again when you close it. The app also supports profiles, each of which has its own configuration for slots and scene collections, which can be used for different users & their individual preferences.

# Stream View
The stream view looks very similar to the OBS multiview to increase usability. But contrary to the multiview, every slot can be freely configured, including the number of slots in the grid.
| 4x6 Stream View | 2x3 Stream View |
| --- | --- |
| ![StreamView](https://github.com/CShark/obs-stream-deck/blob/master/Assets/StreamView.jpg) | ![Alternative StreamView](https://github.com/CShark/obs-stream-deck/blob/master/Assets/StreamView2.jpg) |

The live preview makes use of the virtual webcam OBS introduced to capture the live image using vlc.

## Configuration
You can access the configuration for the current layout using the gear in the top left corner. Here you can configure the number of rows and columns and export or import a preset.

![StreamView](https://github.com/CShark/obs-stream-deck/blob/master/Assets/ProfileConfig.jpg)

## Sets
You can also create sets to group common actions. Plugins in a set will only be triggered once you enter a slot with a different set than the previous one. This allows you to make live-adjustments and not have them overwritten by the Multiview. The Set-Editor is in the top left corner of the StreamView behind the box-icon.

![StreamView](https://github.com/CShark/obs-stream-deck/blob/master/Assets/SetEditor.jpg)

The neutral set is a bit different, as it does not accept any plugin configuration. Instead it behaves just like the last active set which allows it to be part of multiple groups without triggering anything. Might be a bit buggy still, as it is not yet extensively tested.

## Slots
Each slot can be configured by right clicking on it. It allows to set a custom title and scene, allowing you to use the same scene in multiple slots. Here you can also assign a group to each slot. Each of the activated plugins can also be configured in the following dialog. On how to use each of the plugins see the documentation on the plugin. To clear a slot, open the configuration and click the red cross.

![Slot Config](https://github.com/CShark/obs-stream-deck/blob/master/Assets/SlotConfig.jpg)

When assigning a set to a slot, the name of the set will be shown in the bottom of the slot together with the color identification. Slots that reference an unavailable OBS-Scene will have a red background with an exclamation mark.

![StreamView](https://github.com/CShark/obs-stream-deck/blob/master/Assets/Slot.jpg)