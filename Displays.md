The Mirage 2000-5 has its name from the fact that it has 5 main displays:
* [Head-up display (HUD)](https://en.wikipedia.org/wiki/Head-up_display) - French [Visualisation tête haute (VTH)](https://fr.wikipedia.org/wiki/Affichage_t%C3%AAte_haute)
* Left and right [Multi-function display (MFD)](https://en.wikipedia.org/wiki/Multi-function_display)
* Head-level display - French Visualisation tête moyenne (VTM)
* Head-down display - French Visualisation tête basse (VTB)

# VTM #

This is a specialty of the Mirage 2000-5. Being positioned just below the HUD, this screen allows the pilot to see radar related information without moving the head. Like the HUD the VTM's focal point is perceived to be at infinity.

![vtm_default](https://github.com/user-attachments/assets/a967beb7-afd6-413a-a1ec-af52f6eaf49c)

Most radar pictures are displayed in a B-scope (see picture above), the sea and ground radar modes are displayed as Plan Position Indicator - cf. [Radar Displays](https://en.wikipedia.org/wiki/Radar_display) on Wikipedia.

The top left corner shows the radar main mode (`Key: Q` to cycle) and the radar sub-mode (`Key: ctrl-q` to cycle). In the top middle the radar range in nm is displayed (`Key: R` to increase, `Key: E` to decrease). The box in the top right corner shows data from the cursor: Θ shows the the heading of the cursor, Ρ shows the distance of the cursor on the radar.

The cursor can be moved with arrow keys on the keyboard or using a binding to a joystick. On the left side of the cursor the radar distance is shown, on the left side the top and bottom altitudes being scanned by the radar (in ft).

At the bottom of the screen there is a heading scale (showing true of magnetic North depending on the setting done on the VTB). At the bottom on the left the three main weapon guidance modes are displayed: radar (RDR), laser designation point (LDP), GPS. The currently used guidance mode is displayed inside a box and can be changed using `Key: M`.

The scale on the left side shows the radar antenna elevation / radar pitch. The number shows the number of bars (vertical scanning of the radar). The antenna elevation can be changed (`Key: i` for up, `Key: I` (capital i) for down, `Key: Y` for level).

## Air-2-Air ##

A flying target is shown as an open rectangle with a line showing the direction the target is flying at (the longer the line, the faster).

![fgfs-20241228154151](https://github.com/user-attachments/assets/bdf656a6-43ec-45a1-b130-af2dbbf5acfe)

In TWS mode a target can be selected using `Key: y` (and deselected with `Key: ctrl-y`). When the target is selected, then the display is changed to a small cross (still with a line indicating the direction) and the targets identifier is displayed in the lower right corner.
  
![fgfs-20241228154140](https://github.com/user-attachments/assets/1c65f5f6-bb3b-4f64-a69e-ba67ff9aee8b)

To select a target in another air-2-air or air-2-ground or air-2-see mode, the cursor must be moved over the middle of the target and then designated using `Key: l` (small L).

![fgfs-20241228154224](https://github.com/user-attachments/assets/0b7d5c9d-0531-49b4-b481-b3d93f895c04)

## Air-2-Sea ##

Like all ground modes the radar picture is displayed as PPI.

In air-2-sea mode the target is selected and designated using the cursor. A not designated target is shown as a diamond. 

![fgfs-20241228161047](https://github.com/user-attachments/assets/afa14584-7af1-43a6-aca7-455de3b265c0)

When selected the target is shown as a cross. There is no information about direction / speed displayed.

![fgfs-20241228161102](https://github.com/user-attachments/assets/148649e4-0b87-4fc4-abce-f466796b5e71)

## Air-2-Ground ##

The following picture shows a few targets in ground mode (like for sea targets they are displayed as diamonds). Notice that the antenna elevation has been lowered a few degrees (radar pitch scale at left side) and one of the targets (boxed) has been designated using the laser - and therefore the LDP guidance mode is highlighted.

![fgfs-20241228161648](https://github.com/user-attachments/assets/fb749dff-abfb-4fd0-96c0-1d9a5364f5c0)

# RWR #

On the right MFD when clicking lest most button below the screen you can switch to the radar warning receiver ([RWR](https://en.wikipedia.org/wiki/Radar_warning_receiver)) screen.

The screen is actually a combination of a RWR display and a counter-measures dispenser display.

## Counter-Measures Dispenser Display ##

At the right side of the RWR there are 4 indicators for dispensed counter-measures (flares and chaff). It is "could-be" interpretation of the decoy dispenser lights on the right top of the M2000-C canopy.

![image](https://github.com/user-attachments/assets/9bae5346-f34d-4da6-942d-62abbdad451f)

* `LL` = decoy dispenser (Lance-Leurres) - blue: blinks when counter-measures are being dispensed.
* `EM` = chaff (Électro-magnétique) - amber: blinks when remaining quantity is at or below 20. Steady light when remaining quantity is at 0 (empty).
* `IR` = flares (Infrarouges) - amber: blinks when remaining quantity is at or below 20. Steady light when remaining quantity is at 0 (empty).
* `EO` = electro-optical (Électro-optique) - amber: not simulated.

The total quantity of counter-measures simulated is 120. 2 are dispensed every second. No difference is made between flares and chaff in the simulation. Use `Key: q` to start dispensing and `Key: q` to stop dispensing.
