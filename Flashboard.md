Flashboard is a dashboard for robot operators. It includes a dynamic control creation system and integrated vision runners. Through the robot, by creating a simple class, it is possible to control complex GUI controls on the Flashboard. Those controls are created based on code written on the robot. The integrated vision system uses the Dynamic Vision System. It is possible to load filters from the robot, or from files on the computer. Analysis data is sent back to the robot.

## Dashboard

![Flashboard](http://i.imgur.com/CGwkF7n.png)

1. Camera View: View images from robot camera
2. Controller View: View data relating to controllers
3. Data View: View non-editable data. Usually sensor or mode data.
4. Input View: View editable data. ComboBoxes, Input Fields and Buttons.
5. Standard Connection: Indicates the controls connection status.
6. Camera Connection: Indicates the camera connection status.
7. View Mode: Vision view mode selector:
   1. Normal: Normal camera view
   2. Post Processing: Post vision analysis view. Shows analysis results.
   3. Threshold: Vision binary image.
8. Processing Selector: Selector for loaded vision filters. Can be remotly changed as well as locally.
9. Vision Run: CheckBox for vision running. Can be remotly changed as well as locally.
10. Color Filter Editor: Editor for the color filter of the selected processing, if one exists.
11. Toolbar:
    1. File: Currently empty.
    2. Vision: Controlling vision. 
       1. Load Parameters: Opens a loading window for vision parameters in "data/saves" folder.
       2. Save Parameters: Opens a saving window for vision parameters to "data/saves" folder.
    3. Monitoring: Tracking data from the robot.
       1. Show Log: Opens a remote logs window. 
       2. Show Motor Tester: Opens a motor data tracking window.
       3. Show PDP: Opens a PDP data tracking window.
    4. Tools: Work In Progress...
    5. Help:
       1. Show Properties: Opens a properties editor and creator windows.
     