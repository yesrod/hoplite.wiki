## LCD output
On the LCD, the two displayed kegs will rotate through all the defined entries every 
three seconds or so if there are more than two kegs defined.

[[screenshots/hoplite-lcd.jpg]]

The LCD in place (sorry for blurry picture)

<img src="screenshots/hoplite-lcd-tower-closeup.jpg" height="50%" width="50%" >

## Web interface
An example of multiple HX711 units monitoring several kegs, some of which don't 
actually exist (hence the ghost names).

[[screenshots/hoplite-web.PNG]]

## Settings
An example of configuring multiple kegs.  Names and sizes can be set here, though the
rest of the configuration requires manually adding entries via the API.

[[screenshots/hoplite-web-settings.PNG]]

## Hardware
An example of a load platform with four 3-wire load cells.

<img src="screenshots/hoplite-load-platform-top.jpg" height="50%" width="50%" >
<img src="screenshots/hoplite-load-platform-bottom.jpg" height="50%" width="50%" >

The breakout board, attached to the Pi via a 40-pin ribbon cable.  This board attaches to the two HX711 boards via screw terminals, and to the display via RJ45.

<img src="screenshots/hoplite-breakout.jpg" height="50%" width="50%" >

The three platforms with the two HX711 boards that measure them.

<img src="screenshots/hoplite-hx711-modules.jpg" height="50%" width="50%" >
