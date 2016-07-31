The iOS front end consists of four tabs. Switch between tabs by using the tab bar at the bottom of the screen. Each tab is explained in more detail in the following sections.

## 3D view
Displays the currently selected scene in 3d. Drag with one finger to rotate the scene and with two fingers to move the scene. Pinch to zoom. If the scene contains dynamically generated objects, the parameters can be manipulated by using the stepper widgets on the left side of the screen. Tap the name of an object to collapse / expand the object's list of parameters. Use the switch to the right of the object name to temporarily disable updating of the object when parameters are manipulated.

## 2D view
<img src="https://github.com/SCIInstitute/Duality_iosFrontend/blob/master/doc/2dview.png" height="640">

Displays the currently selected scene in 2d. Drag with one finger to move the scene. Rotate with two fingers to rotate the scene. Pinch to zoom. Use the slider on the right side of the screen to change the relative depth / the selected slice. The currently selected depth / slice is shown in the label besides the slider. Use the button in the upper right section of the screen to change the cut plane. Changing parameters for generated objects works exactly as in the 3D view.

## Select Scene
Displays the scenes which are provided by the server. Select a scene and switch to the 3D or 2D view to load the scene.

## Settings
Provides some global configuration options. The options are:
* Server IP: The IP of the Duality server
* Server Port: The port where the Duality server is listening for incoming connections
* Anatomical Terms: Determines whether anatomical terms (sagittal, axial, coronal) or mathematical terms (yz-plane, xz-plane, xy-plane) are used to describe the cut plane in the 2D view
* Background Color: Allows to change the background color in 3D and 2D view by setting an RGB value
* Use Slice Indices: Determines whether the index of the currently selected slice instead of the relative depth is shown in the 2D view. If this option is set but the current scene does not support slice indices, relative depth will be shown instead.
* Caching Enabled: Determines whether caching on the client device's file system is active. If caching is enabled, data sets (downloaded as well as generated) will be stored on the client device. The next time one of these data sets is accessed, the cached data set will be loaded instead of requesting it from the server. **Caution:** If caching is enabled and a data set changes on the server, the front end will load outdated data from the cache. If this happens, use the "Clear Scene Cache" button to reset the cache and force the device to reload the data from the server.
* Clear Scene Cache: Delete all cached data sets. Use this when the cached data has become outdated.