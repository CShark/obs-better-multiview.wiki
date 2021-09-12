# Main Window
When you start the app, you will be presented with the overview window.

On the left side is the configuration and status of the plugins and OBS connection. The status of the plugin is color coded and you can hover over the status color to get a short message depending on the status:
* Gray: Plugin not running
* Red: Plugin faulted, needs to be relaunched
* Yellow: Warning
* Green: Plugin loaded and running

On the right side is the remaining configuration options. You can set the monitor on which the overlay will be launched and show the overlay again when you close it. The app also supports profiles, each of which has its own configuration for slots and scene collections, which can be used for different users & their individual preferences.

# Stream View
The stream view looks very similar to the OBS multiview to increase usability. But contrary to the multiview, every slot can be freely configured, including the number of slots in the grid.

The live preview makes use of the virtual webcam OBS introduced to capture the live image using vlc.

Each slot can be configured by right clicking on it. It allows to set a custom title and scene, allowing you to use the same scene in multiple slots. Each of the activated plugins can also be configured in the following dialog. On how to use each of the plugins see the documentation on the plugin.