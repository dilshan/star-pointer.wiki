StarPointer sensor kit is specifically developed to work with the desktop versions of the [Stellarium astronomy software](http://stellarium.org). To work with the StarPointer sensor kit, this unit needs to be configured as a telescope in the Stellarium software. The configuration steps are listed below:

1. On the main screen, press the _Configuration Window_ button (or F2).
2. Select the _Plugins_ tab.
3. Find the _Telescope Control_ plugin and tick the _Load at startup_ checkbox.
4. Restart the Stellarium.

![Telescope control plugin](images/telescope-control.jpg)

5. Click the telescope icon at the bottom of the Stellarium screen. (or press Ctrl + 0)
6. On the "Slew telescope to" window, press the _Configure telescopes..._ button.
7. Click _Add a new telescope_ button.

![Add new telescope window](images/add-new-telescope-config.jpg)

8. Enter the following values to the "Add new telescope" window:

   - **Telescope controlled by**: Stellarium, directly through a serial port
   - **Telescope name**: StarPointer
   - **Coordinate system**: Equinox of the day (JNow)
   - **Serial port**: select the serial port which connects the StarPointer sensor kit
   - **Device model**: Meade LX200 (compatible)

9. Press the _OK_ button to add a new telescope to the "Telescopes" window.

The above configuration should be done only once. After setting up the StarPointer as a telescope, the user can start the sensor kit as follows:

1. Click the telescope icon at the bottom of the Stellarium screen. (or press Ctrl + 0)
2. On the "Slew telescope to" window, press the _Configure telescopes..._ button.
3. On the "Telescopes" window, select StarPointer and press the _Start_ button.

![Telescopes window](images/telescope-start.jpg)

StarPointer and Stellarium must have the **same** date/time and location to get accurate results.  If the date/time and the location coordinates do not match, the Stellarium will show erroneous results, and the telescope movements will begin to appear with glitches. 

All the above-mentioned Stellarium configuration steps are shown in the [video available here](https://youtu.be/OOE7l4sul2Y).

If StarPointer is not properly aligning, reconfigure the sensor kit using the [StarPointer sync tool](StarPointer-Sync-tool). Also, a weak backup battery or a strong magnetic field can produce erroneous results with the StarPointer sensor kit.