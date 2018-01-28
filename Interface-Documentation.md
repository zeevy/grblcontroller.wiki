# Interface Documentation

## Machine Status Panel
![](https://raw.githubusercontent.com/zeevy/grblcontroller/master/doc/wiki/MachineStatusPanel.png)

* Button 1: Grbl soft reset button. (asks for confirmation)
* Button 2: Bluetooth device connect and disconnect button.
* Button 3: Menu drop down
* Button 4: Machine current status as reported by grbl ? query.
* Button 5: X,Y and Z co-ordinates. These co-ordinates will change to color if corresponding limit switch is triggered.
* Button 6: Machine position as reported by the grbl ? query.
* Button 7: Work position as reported by the grbl ? query. Z axis co-ordinate will change to red color if TLO is active.
* Button 8: Shows current active coordinate system, Units and Distance mode.
* Button 9: Current feed rate as reported by grbl ? query.
* Button 10: Buffer status on grbl. (need to enable via 0=2)

***

## Jogging Control
![](https://raw.githubusercontent.com/zeevy/grblcontroller/master/doc/wiki/JogginTab.png)

* Buttons 1 to Button 10 are used to control the machine jog direction.
* Button 11: Short click will do machine homing using **$H**. Login click will set all axes location in the active coordinate system to zero using **G10 L20 P0 X0Y0Z0**. Both methods will ask for a confirmation.
* Button 12: Short click will send the jog stop command **0x85**. Long click will move the machine to zero position using G0 rapid move. Z-Axis will be moved up first, X and Y will be moved at the same time then Z is moved to zero position. Long click will ask for confirmation.
* Button 13: This button will turn to red color if alarm is active. Clicking on this will clear the alarm.
* Button 14 to Button 16: Short click will set selected axis position to zero using **G10 L20 P0 X0|Y0|Z0**. Long click will move the selected axis to its zero position using G0 rapid move. Both methods will ask for confirmation.
* Button G54, G55, G56, and G57 are used to select or set the coordinate system. Short click will select the corresponding coordinate system while long click will save the current work position in the corresponding coordinate system.
* Button 17 to Button 20 are custom button which needs to be enabled in settings. These buttons supports both short and long clicks and can be used to send custom commands.

***

## File Streaming Tab
![](https://raw.githubusercontent.com/zeevy/grblcontroller/master/doc/wiki/FileSenderTab.png)

* Area 1: This button is used to select a gcode file stored in phone memory or external memory. gcode file must end with any of the supported extensions.
* Area 2: This will report the total lines in the gcode file and number lines sent while streaming. Line count will not include comment lines.
* Area 3: Shows the time taken while streaming.
* Area 4: Shows current overrides percents (feed and spindle) reported by grbl. It will also shows spindle speed if variable spindle is enabled.
* Buttons **F1** and **F10** are used to change the feed overrides.
* Buttons **S1** and **S10** are used to change the spindle overrides.
* Buttons **R100**, **R50** and **R25** are used to change the rapid overrides.
* Buttons **Spindle**, **Flood** and **Mist** are used to toggle their status.

***

## Probing and TLO Section
![](https://raw.githubusercontent.com/zeevy/grblcontroller/master/doc/wiki/ProbingTab.png)

* Area 1: Used for setting the feed rate of probing.
* Area 2: Used to set the probing plate thickness.
* Area 3: Used to set the total distance to probe from the current position.
* Area 4: It will display last successful probing position of Z-Axis.
* Area 5: It Shows the current active TLO.
* Switch 6: When on it will auto zero the Z-Axis based on the probing plate thickness after a successful probe. This will toggle to off position after a successful probe.
* Button 7: **Probe** clicking on this will start the probe cycle using **G38.3**. Before probing it retrieves current distance mode (G90, G91) and units (G20, G21) and restores them after probing completed.
* Button 8: **Probe + TLO** this used of tool change. 
1. Probe with the first tool with out "Auto Adjust Z-Axis" enabled.
2. Change the tool
3. Press **Probe + TLO**, this should be done at the same place where you have done step 1.
4. TLO is applied using **G43.1** as abs(lastProbe) - abs(currentProbe)
* Button 9: **TLO Cancel** Click on this will cancel current tool length offset.

***

## Console Section
![](https://raw.githubusercontent.com/zeevy/grblcontroller/master/doc/wiki/ConsoleTab.png)

* Area 1: This button is used to toggle the Grbl status messages in console.
* Area 2: This will display the last 128 commands sent to Grbl.
* Button 3: Short click will send the commands typed in the text box to Grbl. Long click will clear the console messages.
* Area 4: This is where you type in your custom commands to Grbl.


