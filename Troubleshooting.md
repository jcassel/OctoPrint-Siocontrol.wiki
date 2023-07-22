## Filament Runout Setup (FRO)
* Printer Pauses when an OP Point is changed that is not the Filament Runout sensor. Log shows `octoprint.plugins.siocontrol - INFO - Detected Filament RunOut` 
> Check to see that the setting in integrations for the FRO has the correct Active level selected. If it is in reverse changes in IO State can trigger Runout sensor to trigger since it is already triggered prior to initial setup / connection. 


## Themeify 
* IO number selectors too narrow(difficult to tell what IO number is selected). 
> Add a custom style named ".siocontrol_InNumber" for "width" at a value of "120%". This will correct the UI to make it easier to visualize the numbers in the IO selectors  