# OctoPrint-SIOControl
The Serial IO Control OctoPrint plugin, Adds a sidebar with on/off buttons for controlling of Outputs and monitoring of Inputs. It is also a SubPlugin for integration with PSU control, incorporates a physical EStop and simple Filament runout sensor. Serves as an alternative IO control for users that are not using a Raspberry Pi or other device that can take advantage local IO. Requires a Microcontroller as the IO.

![sidebar view](https://github.com/jcassel/OctoPrint-Siocontrol/blob/main/Assets/img/SideBarExample.PNG)

With the Serial IO Control and an inexpensive Micro controller you can add Serial IO 
to any OctoPrint instance. Use a micro controller like the 
Esp8266/ESP32, Arduino Mega, Nano or some other MCU capable of Serial communications. 

Use the micro controllers Digital IO from within the Octoprint interface. An alternative to using GPIO/local IO on a Raspberry Pi like device. Great for Windows users as well as users of other linux devices that do not have native IO like the Raspberry Pi. 


