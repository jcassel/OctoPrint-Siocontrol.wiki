Install via the bundled [Plugin Manager](https://docs.octoprint.org/en/master/bundledplugins/pluginmanager.html)
or manually using this URL:

    https://github.com/jcassel/OctoPrint-Siocontrol/archive/main.zip

## Getting Started
First you should choose the IO controller and ensure it is working as expected. Ensure you know what IO numbers are setup as Inputs and Outputs. Once ready continue on. If you are not sure on this topic, there are some hardware options listed at the bottom that require little to no knowlege of programing an MCU.

Before you plug in your IO device, you should ensure that you can connect to your printer. Make note of the port that your printer is on. The SIOControl can sometimes be mistken by OctoPrint as a printer. 

## Configuration

### Serial Connection
![Connection and integrations](https://github.com/jcassel/OctoPrint-Siocontrol/blob/main/Assets/img/SettingsExampleConn.PNG?raw=true)
		   

Configure the Serial Port Details. (Enter the settings dialog for the SIOControl PlugIn) 
- Port Path(Linux) or Port Name(Windows). You may need to hit refresh to see the new port for your IO. 
- Baud rate (default firmware is 115200)  
- Sensing/reporting interval (default is 3000ms (3 seconds)). There should be no problem setting this higher or lower. Higher interval is good if you have a slower PC. Keep in mind that the IO Device will report on any changes in the state of the IO so even when the interval is high, you should not miss any transitions. 
- Push the connect button at the right of the Port selection. This will use the settings to try to connect. If it fails to connect, check your USB connection and ensure that your selecting the correct port. 
Save these settings check in the lower left navigation pain. It should now say "Connected". If not you may not have put in the correct connection details. You can now reopen the SIO setting and assign the rest of the details as needed. 

### Integrations 
![Integrations](https://github.com/jcassel/OctoPrint-Siocontrol/blob/main/Assets/img/SettingsExampleIntegrations.PNG)

Simple selections for integrations (Optional)
- Enable and select IO point for PSU Control Sub Plugin.
- Enable and select IO point for physical EStop.
- Enable and select IO point for Filament runout sensor.


### IO Configuration
IO assignments are part of the firmware. Depending on what board you have and if you have changed the Firmware you can find the defaults listed in the firmware [wiki](https://github.com/jcassel/OctoPrint_SIOControl_Firmware/wiki).

![IO Configuration](https://github.com/jcassel/OctoPrint-Siocontrol/blob/main/Assets/img/SettingsExampleIOConfig.PNG)

As you add SIO configurations they will appear on the side bar for interaction and monitoring:
- select icon using icon picker (or typing manually) for easy identification
- Type in a short name for the device connected to the IO Pin
- Select the IO number for your IO point. Note that the available numbers just a list of numbers, if you select a IO number that does not exist, you will get an error message. 
- Select if device an Input or an Output and what is its active state.
  - Out_HIGH means that this Pin is an output and its resting state is LOW. When turned on, it will go HIGH (To V+).
  - In_LOW means that this is an input and its resting state is HiGH. When it is turned on it will go LOW(To ground).
- select if IO point should be on or off by default after/on startup.(Only applies to Outputs)
  - Off would mean that no command will be sent to the IO after start up. 
  - On would cause a command to set the Pin to its active level after start up of OctoPrint.


### Note:
Configuration of a IO Point makes it accessible in the sideNav. It is ok if the IO Point is used by the other integrations like PSUCorol. Inputs and outputs not configured at the device level from within OctoPrint. Misconfiguring a Pin in the interface will not change the pins type in the controller. To set the pins IO type see the directions for that device. The official example firmware repositories all have some general instructions on how to set IO point types either in the device code or as part of the readme. 

IO Point numbers and configurations must match the IO device firmware setup. The [OctoPrint-Serial IO Board](https://www.tindie.com/products/softwaresedge/octoprint-serial-io-kit/) offered on Tindie has 2 relays, 1 Status LED, 4 designated inputs and 6 other IO points that can be setup as either inputs or outputs. 

## Setting filament runout sensor
This feature sends a pause command to the printer when the IO point is activated. This will only happen if OctoPrint has the status of “printing”.  Essentially, it does the same thing as one was to push the pause button on the OctoPrint console.  To make this really useful and allow for changing of the filament, you have to add some scripting to OctoPrint so it can take appropriate actions when it is asked to pause a running print.   

When OctoPrint pauses a print job, the printer will stops and the head remains in the same position it was in when the pause was issued. This is not a good place to change the filament. What is needed is a way to move the head to a good spot to change the filament. This can be done with a script that is evoked when the printer is paused.  Let’s add a script to OctoPrint that will run when a print is paused. 
Navigate to the OctoPrint Settings GCODE Scripts dialog, as seen in this image.  You will have to scroll down a little to see the 2 scripts that we are interested in.  

"After print job is paused" and "Before print job is resumed"

![GCodeScript](https://github.com/jcassel/OctoPrint-Siocontrol/blob/main/Assets/img/GCodeScriptDialogFR1.PNG)

__In the After print job is paused script section, enter this script.__ 

```
{% if pause_position.x is not none %}
;set to relative movement XYZ then E
G91
M83
; move Z by 20mm, Retract filament of 0.8mm
G1 Z+20 E-0.8 F4500
; set to absolute movement XYZ then E
M82
G90
; move to a safe XY position, ***Change this if needed***
 G1 X0 Y0
{% endif %}
```

Now when every OctoPrint pauses a print, it will move as described in the script you entered. The example here sends the Z up by 20mm above the current layer. And then moves the head to X0 and Y0 (Likely front left of your printer) to make it easy for you to do a change of the filament.  

Now we need to ensure that when we resume the printer it starts back at the correct spot without hitting the print in progress. 

In the Before print job is resumed script section, enter this script. 

```
{% if pause_position.x is not none %}
;set to relative movement for E
M83
; re-prime nozzle so when we start to print it is good to go.
G1 E-0.8 F4500
G1 E1.6 F4500
; set to absolute movement for E
M82
; set to absolute movement XYZ
G90
; reset E’s position to the original position it was in at pause 
G92 E{{ pause_position.e }}
;**** use M83 or M82(extruder absolute mode) according what your slicer generates****
M82 ; set extruder to relative movement 
; move back to pause position XY first and then Z (avoid hitting anything on the xy move)
G1 X{{ pause_position.x }} Y{{ pause_position.y }} F4500
G1 Z{{ pause_position.z }} F4500
; reset to feed rate if needed.
{% if pause_position.f is not none %}
G1 F{{ pause_position.f }}{% endif %}
{% endif %}
```


