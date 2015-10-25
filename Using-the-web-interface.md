The web interface should be fairly straight-forward to use. On the Raspberry Pi, it is available over WiFi at http://10.1.1.1. Through the ethernet connection, it is available on http://10.0.0.10. If you are running it on your own computer, it should be on [http://localhost](http://localhost). You should be presented with something similar to below:

[[images/web1.jpg]]

If the status bar is not green, check that the server software (picopterx) is running. 

## General notes
When performing any of the actions below, ensure that no other task is running - the status bar should say "All stop. Standing by.". The system will not perform another task if it is already running another. 

Autonomous actions can be stopped at any time by either pressing the **All Stop** button or simply switching out of guided mode.

## Performing an auto-takeoff
1. Ensure that the hexacopter is started and that it has a GPS lock. Ensure it is in PosHold mode.
2. From the waypoints tab, click on the dropdown box next to "Begin Flight". Select "Take off". From the popup, specify the height that you wish to take off to and press Begin. The server is now waiting for authorisation to take off.

   [[images/web2.png]]
   [[images/web3.png]]
3. Arm the hexacopter.
4. Switch to GUIDED mode. The hexacopter should now be performing the automated takeoff. After the take-off is complete, ensure that the throttle stick on the controller is in the centre position to ensure that there is some thrust when switching back to manual mode.

##Performing waypoint navigation
1. From the waypoint tab, select the pattern that you wish to use.
2. Click on the "Edit" button. The map is now in edit mode.
3. To add waypoints, click on the map. You can drag markers around to reposition them. 

    [[images/wpt1.jpg]]
4. If you wish to specify specific points at which the markers should be at, use the waypoints editor. This is located below the map.

     [[images/wpt2.png]]
5. In the waypoint editor, an altitude of 0 means that the altitude will not be changed. If set to any other value, this specifies the **absolute** altitude that the hexacopter will fly to (relative to ground/take-off point).
6. Once the waypoints are entered, press "Edit" again to exit edit mode. Press "Begin Flight" to begin the mission.

### Spiral mode
Spiral mode actually allows the hexacopter to either fly in a 2D circle, 2D spiral or 3D spiral. A 2D spiral is specified by two control points (waypoints 1 and 2). The first control point is always the centre of the spiral/circle. The second control point either specifies the radius of the circle or the starting point of the spiral. If provided with a third control point, a spiral pattern is created. The third control point specifies the end point of the spiral. At this point, it is still a 2D spiral. To make it a 3D spiral, you must specify the start and end altitudes using the waypoint editor. The start and end altitudes must be specified on the second and third control points. These values are both relative to the ground/launch point. If only one altitude is provided, it will remain a 2D spiral. 

##Perfoming user tracking
The user tracking capability allows you to use your geolocation enabled device (e.g. smartphone) to make the hexacopter follow the location of your device. Since there is a possibility of your device sending bogus location data, currently the user tracker is geofenced to only accept locations that are roughly within James Oval.

User tracking is enabled by switching to the Tracking tab and clicking on "Track User". This mode is stopped by pressing "All Stop" or switching out of guided mode.

##Performing object tracking
The object tracker is set to track whatever object the object detection system has been set up to detect. Object tracking is enabled by going to the Tracking tab and clicking on "Track object". Object tracking will not work without the camera functioning.

##Taking pictures mid-flight
Capturing pictures without any HUD data may be performed by going to the "Mapping" tab and clicking on "Take Pictures". The status bar should say that it is now taking pictures. As no other autonomous action can be performed while this is being done, its use in this current form is somewhat limited.

##Performing environmental mapping
The environmental mapping routine is engaged by going to the Mapping tab and pressing "Begin mapping". From the popup, you must manually enter the rotation radius that you wish to use (e.g. 7m). If you click on "Auto (LIDAR)", it will use the current LIDAR value as the rotation radius. It will perform three rotations at this radius, increasing the altitude by 1m each rotation. 

[[images/map1.png]]

###Downloading captured pictures from environmental mapping
A directory listing of captured pictures is presented by going to [http://url/pics](http://url/pics). This can also be accessed by clicking on the "Download" button from the Mapping tab. As there are many pictures, use a tool like DownThemAll! to download them. Or better yet, connect via SFTP using FileZilla and download them that way.

##Joystick control
The web interface allows you to use a joystick to control the hexacopter. This is accessed by clicking on "Other->Joystick". In practice, this behaviour is highly discouraged and should only be used in the simulator. There is a 2s safety timeout on the Joystick inputs, but a hexacopter can move very far in 2 seconds...

##Camera calibration
The camera mode and thresholding settings can be calibrated directly from the web interface. This is accessible via "Other->Camera calibration". From the dropdown menu, it is possible to select the camera mode to use.

[[images/cam1.png]]

Selecting the "Colour training" option allows the thresholding parameters to be configured. 

[[images/cam2.png]]

You can use the sliders to manually set the threshold values, or can choose from one of the presets. Note that these only take effect when you press the tick button (manual set). You can also choose to perform an auto colour learning. Observing the camera feed, you should see a box in the centre of the frame. This is the area that will be used for colour training. The colour to be trained to should fill this box completely. Use the size adjusters (up/down buttons on the form) to adjust the size of this box. Once in position, press the auto learn button (the one that looks like an eye). The sliders should adjust to reflect the auto-learned values. Remember to switch out of camera calibration mode to resume object detection.

##Data review
Waypoint runs can be reviewed from the "Other->Data review" tab. Selecting an entry from the dropdown list will display the track that the hexacopter took (red line) as well as a set of markers for any location at which an object was detected. You can also export this data in GPX format by clicking on the dropdown arrow next to the "Show" button and selecting "Export (GPX)". It will be a zip file containing the GPX track, the raw waypoints log, and the set of pictures of detected objects.

[[images/review1.jpg]]