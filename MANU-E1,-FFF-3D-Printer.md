# Step 1. Unboxing

After receiving the package, make sure that you are opening the box the correct way. There is shipping labels and a warning sticker on the package.

Place the package on the floor and cut open the tape on top.

The package contains on top all the accessories, and below them, the printer.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/0e72329aa629389b13c7588b254d58ca731b2a84/Assets%20-%20Images%20and%20PDF/MHE3DP1Opening%20the%20cardboard%20box.jpg)

## Included Accessories:

1. Power supply
2. Extra Hot-end package
3. Power cord
4. Bowden tube
5. Spool holder
6. Stylus: Enables easier touchscreen operation
7. Hex key set:
   a. 1.5mm
   b. 2mm
   c. 2.5mm
   d. 3mm (used for removing fan cover and hotend)
8. Side Cutters: For cleaning filament ends and support materials from printed parts
9. Spatula set: For removing printed parts and cleaning the build plate
10. Brush set:
    a. Nylon brush: Cleans extruder motor gear and inside the machine
    b. Brass brush (Black): Normal nozzle cleaning; tough extruder gear cases
    c. Stainless steel brush (Grey): Tough nozzle cleaning
11. Two build plates:
    - Standard Manu Easy Acrylic Build Plate suitable for printing PLA filament
12. Top plate: Recommended for maintaining machine warmth and stability during printing
+ Two spools of PLA filament (1.75mm diameter)

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/0e72329aa629389b13c7588b254d58ca731b2a84/Assets%20-%20Images%20and%20PDF/MHE3DP1Accessories.png)

## Opening the first layer of the box

1. Collect the accessories[1.]
2. Lift out the top cover foam[2.]

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00001.jpg)

## Lift out the printer

The printer frame has packaging foam has cutouts [1.] carry handle holes [2.], and the from where its possible to grab the machine and pull it out without pulling out the foam pieces[3.]. It's recommended to have two people to help with lifting out as it weighs close to 30kg.

Note about packaging: Save the product packaging and protection foams in case of guarantee services.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00003.jpg)

## Install the top cover and the bowden tube.

Place the top cover [1.] on the top of the printer. It helps to stabilize the print temperature and improves print quality. Install the Bowden tube into the quick connector hole on the side of the printer [2.] and on the extruder arm inside the printer [3.].

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00006.jpg)

## Install the filament spool

Thread the spool holder [1.] manually into hole [2.] with moderate force. Position a filament spool [3.] on the holder ensuring that the filament [4.] can smoothly feed from the spool to the inlet. Ensure the spool's rotation matches the pictured side as it's crucial for the filament to unwind freely without tangling. Gently push the filament into the tube until it moves freely as far as it can go.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00002.jpg)

## Connecting power

Connect your power plug [2.] on receptacle [1.] facing flat side toward the back of printer. Press the power switch [3.] to turn on the machine. To turn off power, just press the switch in off-position [4.]. To remove the power plug make sure to pull it from the connector frame, not from wire (it has a strain relief safety lock).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00007.jpg)

## Next steps

Now the printer is powered up and we are ready to use the touchscreen to setup Wi-Fi and to load the filament (next steps).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00004.jpg)

# Step 2: Connecting to Wi-Fi

## Info

The MANU Easy 3D Printer 1.0 arrives fully assembled and factory calibrated, equipped with the Duet 2 Wifi Electronics board. To connect, you'll need any PC, Mac, or Linux computer with a web browser and access to a Wi-Fi network. All communication occurs within the Local Area Network (LAN), ensuring safety as there's no connection to the wide area network (internet).

This printer operates using .gcode files generated through slicing software (like Simplify3D) and sends these files to the printer via a Wi-Fi connection.

For this tutorial, we need to use the printer display and computer which is connected to the wifi.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/6901362cb25f9a370515b911f04842909a738943/Assets%20-%20Images%20and%20PDF/OHMHE3DP1Info.png)

## Connecting the printer to Wi-Fi

To connect the printer to your Wi-Fi network, follow these steps:

1. Press the Console button on the display.
2. Check your Wi-Fi name (SSID) and password.
3. Access the On-Screen Keyboard by tapping the top right corner of the display (button 2).
4. Use the Shift button on the opened keyboard screen to display additional characters if needed.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/6901362cb25f9a370515b911f04842909a738943/Assets%20-%20Images%20and%20PDF/OHMHE3DP1Connecting%20the%20printer%20to%20Wi-Fi.png)

## Configuring the Wi-Fi

1. Type in M552 S0 and press ↵. Note: For first-time use only, necessary if the printer is already connected or showing network errors.
2. Enter the Wi-Fi network name and password using the following format: M587 S"Wi-Fi network name" P"Wi-Fi password" and press ↵. For instance, if your Wi-Fi network name is XYZ and the password is 12345, type: M587 S"XYZ" P"12345" and press ↵.
3. Finally, type and send M552 S1 and press ↵. Wait for a moment as the printer connects to the network. The printer's IP address will then display in the console.
4. If there's an error in typing the network name, you can delete all saved Wi-Fi networks with M588 S"*" by pressing ↵ and start the process again (note: send it when the Wi-Fi is idle, M552 S0).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/6901362cb25f9a370515b911f04842909a738943/Assets%20-%20Images%20and%20PDF/OHMHE3DP1Configuring%20the%20Wi-Fi.png)

## Connecting for the First Time

1. Confirm that the printer is successfully connected and take note of the IP address displayed.
2. Ensure that the Wi-Fi name is correct and that your computer is connected to the same network.

(Picture 3,4 Network selected in Windows 10)

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/6901362cb25f9a370515b911f04842909a738943/Assets%20-%20Images%20and%20PDF/OHMHE3DP1Connecting%20first%20time.png)

## Connecting for the First Time

1. Ensure the printer's Wi-Fi is disabled (Wifi OFF) and no networks are configured.
2. Check the IP address displayed on the screen and connect your computer to the same Wi-Fi network.
3. Navigate to the System tab.
   - (Picture 5 Note: The web server operates within the printer and connects solely to the local area network. It uses normal HTTP and may display as "not secure" in browsers like Chrome (as shown in the picture)).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/6901362cb25f9a370515b911f04842909a738943/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Connecting%20first%20time.png)

## Open Config.g

Browse and click other file named Config.g

(Picture 6)

## Find the row M552

There is row M552 in the beginning of the config.g document. Change the row to
● M552 S1 to have wifi enabled by default (Most Recommended).
● M552 S0 to have wifi disabled by default Slide

(Picture 7)

## Wi-Fi troubleshooting

Note about 2.4 GHz networking:
● In most cases Wi-Fi routers automatically handle all devices
● But in some cases, wifi router may have two separate network names (SSID). In that case make sure to connect to the option without “_5G” in the name because the printer has 2.4 GHz Wi-Fi module and cannot connect to a 5 GHz Wi-Fi network.
● Usually the router doesn't need any configurations after this and devices in 2.4 GHz and 5 GHz can communicate automatically in local area network. Note about the M587 S”XYZ” P”12345” command.
● Remember check and use capital letters if any in the SSID name
● Maximum password length: Maximum command lenght is 42 characters in the current display on-screen-keyboard version. If you have very long SSID name or password name, it may be necessary to shorten them.
● Wi-Fi network without password, use for example P”12345678” instead for the password.

# Step 3. Simplify3D

## Install Simplify3D

ーAfter login, Download latest software Version from here.
ーInstall simplify3D software
ーOpen the software.

(Picture 8,9)

## Download Material Printing Profiles (.fff files)

Make sure to download the latest version of profiles from (https://wiki.mehtaheino.com/manu-easy-1-0)

Download profile for the material that you are going to print.

The Manu Easy 3D Printer supports currently Cura and Simplify3D Software.

Select the folder for Simplify3D and download the .fff profiles the correct material.

Make sure to use the correct profile for the filament that is used.

(Picture 10)

## Import Material slicing profile (FFF)

ーClick on “Import FFF profile”.
ーChoose downloaded profile and import the profile.

IMPORTANT:
Make sure to use correct slicing profile. Wrong profile may cause the printer to crash and potentially break your 3D print / printer.

(Picture 11)

## Import your STL file

一Press the Import button to import your STL file.
一Locate your file and open it.
一The model will appear on the main page of simplify3d.

(Picture 12)

## Choose the profile

- Edit process 1

- > Add one process if there are none.
- > Simplify3D processes can be used to change settings while printing. (See advanced tutorial)

- Select Profile

- > Choose the profile for the material you are printing.
- > If you do changes like disable/enable supports then click “Update Profile” to save the changes.

IMPORTANT:
Check carefully that you have the right profile. Choosing the wrong profile can cause a damage on your print or printer!

(Picture 13)

## Profile setting

ーEnable support if your model has overhang more than 50 degree.
ーSet the infill percentage if needed.
ーPress OK to continue.

_If you need to customize any settings, click “Show Advanced”. Some usual modifications are for example Support type: Everywhere or Build platform only. Perimeters (walls) count can be increased to have more strength. See advanced tutorial for more info._

(Picture 14)

## Profile setting

ーEnable support if your model has overhang more than 50 degree.
ーSet the infill percentage if needed.
ーPress OK to continue.

_If you need to customize any settings, click “Show Advanced”. Some usual modifications are for example Support type: Everywhere or Build platform only.
Perimeters (walls) count can be increased to have more strength. See advanced tutorial for more info._

(Picture 15,16)

## Save g-code

ーCheck your model on preview
> You can check your model by layer to layer.
> Slide the layers bar on bottom to view individual layers and to troubleshoot if there is any problems.
ーChoose Toolpaths to Disk.
ーSave the created g-code
ーThe g-code file is later sent to the printer.

(Picture 17)

## How 3D Printing Works?

1. Create 3D Model
3D Model can be created using CAD software like Autodesk Fusion 360, Solidworks and others. Printer uses stl file format. Or, ready 3D Models can be also downloaded from thingiverse.com, grabcad.com for free.

2. Slicing 3D Model
After importing STL file (3D Model) to the slicing software, it is prepared (gcode, movement commands) to use in the 3D Printer.

3. 3D Printing
Browse the gcode file (prepared file from slicing software) and click to print.

4. 3D Model ready to use
When printing is ready, remove the part from the machine.
Post-processing may be required depending on geometry (supports).

## About the slicing process

Additive manufacturing, or 3D printing as itʼs often called, is a manufacturing process that has been developing steadily since 1984. Invented by Charles (Chuck) Hull in 1983, the process allows three-dimensional objects to be printed from digital data. 3D printing (or additive manufacturing) is a process of making three dimensional solid objects from a digital file. The creation of a 3D printed object is achieved using additive processes. In an additive
process an object is created by laying down successive 2D layers of materials, layer by layer until the object is created. Each of these layers can be seen as a thinly sliced horizontal cross-section of the eventual object. 3D printing is a bit like making a loaf of bread in reverse. ʻImagine baking each individual slices of bread and then gluing them together into a whole loaf (as opposed to making a whole loaf and then slicing it, like a baker does). 3D printing is the process of creating an object, from thousands of tiny slices; slice by slice.

## About Creating STL files

一You can export 3D Models in .STL file format in almost any 3D Modeling software like Solidworks.
一Its important to check the stl export file properties, such as angular tolerances and deviation (we recommend 0.05mm deviation and 3 degrees or less for high quality parts.)
一Another option is to download ready stl file directly from free websites such as thingiverse.com, grabcad.com, myminifactory.com

(Pciture 18)

# Step 4. First print on MANU Easy

## Info

Requirements are:
1. Filament spool 1.75mm diameter (PLA filament comes with the printer)
2. Build plate which is suitable for the material (Acrylic build plate comes with the printer)
2.1. Different materials need different types of build plate.
2.2. Acrylic build plate works for PLA (most common printing material).
3. Slicing software ready to make gcode files from STL 3D models (Simplify3D – Recommended)
4. Correct material profile for the slicing software (.fff file for Simplify3D; .fff contains settings for the printers & printing materials)
5. Wi-Fi setup ready to send or upload gcode files to 3D printer

(Picture 19)

## Inserting the build plate

Manu Easy 3D Printer has a self calibrating build platform.
Prints are done on plastic plates and it is very important to use correct plate that supports the filament.
For PLA print, use the Acrylic buildplate (supplied with the printer)
The machine may crash if print is started without buildplate so always remember to insert it first.
Make sure to check that the plate is sufficiently clean and doesn't have any protective film or leftover prints on it (the supplied plates are fully ready to use out of box).

(Picture 20)

## Prepare filament spool

Check the filament wire end.
If it is deformed, make sure to cut the deformed part at the end for easier loading process. (sidecutters are included with the machine).
It is highly recommended to clean the end of nozzle before loading but it should be fine as long as it moves in the teflon tube without a lot force while inserting.

(Picture 21)

## Loading the spool

First make sure filament spool is seated properly as shown in picture. 
Make sure it is not tangled to twisted.
Make sure the spool is unwinding towards the back to ensure it works properly.
The filament has to be pushed inside the teflon tube until it reaches the end of tube.
There is currently two ways to load filament.
● Run the extruder motor from display
● Manual insertion

(Picture 22)

## Preheat the machine

Currently the nozzle has to be preheated before inserting filament.
There is a shortcut [1] at the printer display to heat up the nozzle to 200 degrees.

_Make sure not to touch the nozzle while it's hot!_

(Picture 23)

## Insert the filament (display)

After the nozzle has preheated:
● [1] Run the extruder motor from display
● [2] Push the filament by hand just a little bit so that the motor is able to catch it (you will feel that now it is being pulled slowly in)
● [2] You have to repeat the Extrude 10mm button click 3-4 times until there is filament coming out of the nozzle (inspect inside machine).
Make sure the extruded filament color matches the spool color. Now the nozzle is filled with the new material and is ready to print.

_Note: Carefully pull the filament string from inside machine after loading. Do not touch the hot nozzle! Use a soft brass brush to clean nozzle if dirty (comes with the printer)._

(Picture 24, 25, 26)

## Insert the filament (Manually)

This method is usefully for quick filament changes.
After the nozzle is preheated, it is possible to move filament manually.
For this we need to manually operate the toolhead (arm) and then push the wire in or pull it out.

_By turning the lever [1], we can release the filament. This allows to manually push filament in or out. [2]_

(Picture 27,28)

## Starting the first print

Now after filament is loaded and printing bed is inserted we can send our first gcode.
[1] Just click upload and start and navigate to the print file and send it.
[2] There is also ready sample prints in the printer that can be started with the web user interface. Just browse to jobs tab and there should be ready samples folder.

(Picture 29)

## Inspecting first layer and proper starting

It is recommended to check that the first layers starts well without problems.
The printer cleans nozzle in corner of plate before starting [1]
The first layer should look somewhat similar to the image on right [2]. 
If there is no material coming out, then recheck the loading process.

_If you are still experiencing problems, feel free to contact support@mehtaheino.com_

(Picture 30)

## Removing the part.

To remove the part is important to:
1. Not to bend the plate too much.
2. Be careful not to hurt yourself while removing.
The part is printed on a raft layer which helps removing a lot and works with almost any printing filament.
After print is ready, bend the plate carefully and check if the part already pops out. If not, you may need to use the supplied spatula tools to peel in between the first layer and the plate.
After it is removed, make sure to remove any pieces of plastic from the plate. Reinsert the plate and its ready to print again.

(Picture 31)

# Step 5. Material selection guide

## Different types of filaments

There are currently three main groups of filament supported in the Manu Easy 3D Printer:
- PLA
- Polypropene
- Thermoplastic Urethanes
- PETG
The extruder design makes fiber reinforced special filaments work really well in the printer. The usage of plastic build plates ensures that there are no first layer issues with the right combination of plate material and the filament, even with the most difficult to print materials.

## Top facts about the Manu Easy 3D Printer
The first layer relies on an accurate co-polymerization reaction between the filament and the bed. Accurately adjusted first layer temperature makes the part stick just the right amount. There is no need for tape or glue while printing, and the print repeats always same way without extra hassle. There is no heated bed and because of this, there is very minimum amount of fine particles created in the printing process in air.

## Selecting the right combination of material, build plate & nozzle
Build plate Nozzle Feature

PLA
- XPLA
- EPLA
- Textura (Wood fiber)
Acrylic (PMMA) Brass
Rigid easy to print plastic. Made from bio-based products and eco-friendly

Thermoplastic Urethanes
- TPU-95
- TPU-85
- TPU-55
- Easyflex
Acrylic (PMMA) Brass
Most flexible material which is a common urethane rubber

Polypropylene
- OBC PE
- PP (PP) Polypropylene Brass
Soft flexible material which is very durable.

PETG
- PET
- PETG (PC) Polycarbonate Brass
Stiff and very durable plastic.

Carbon Fiber (CF)
- RIGID X [CF-reinforced PETG] (PC) Polycarbonate Stainless steel
Excellent chemical, heat and UV-resistance of regular PETG with the strength and stiffness of carbon fibers.

Glass Fiber (GF)
- Xstrand PP-GF30 (PP) Polypropylene Stainless steel
Highly resistant 3D polypropylene prints of functional prototypes and demanding industrial applications

Recognizing build plate
Build plate Sanding

PLA
- XPLA
- EPLA
- Textura (Wood fiber)
Acrylic (PMMA) One dot Machine sanding 120
Hand sanding 240

Thermoplastic Urethanes (TPU)
- TPU-95
- TPU-85
- TPU-55
Acrylic (PMMA) One dot Machine sanding 120
Hand sanding 240

Polypropylene
- OBC PE
- PP (PP) Polypropylene
Polypropylene Three dots Hand sanding 240
Machine sanding 320

PETG
- PET
- PETG (PC) Polycarbonate
Two dots Machine sanding 120

Carbon Fiber PETG (CF)
- RIGID X [CF-reinforced PETG] (PC) Polycarbonate Two dots Machine sanding 120

Glass Fiber PP (GFPP)
- Xstrand PP-GF30 (PP) Polypropylene Three dots Machine sanding 120

Nylon
- Adura Nylon Four dots

# Step 6. Slicing best practices / Generating Gcode

## First make sure you have the right profile for your material.

This tutorial goes through main points to achieve successful prints quickly and easily. It's best practice to evaluate the 3D model for the following features and enable slicer settings as follows when necessary.

## Infill

Infill of object impacts the length of printing time and the strength of material. Higher infill percentage increases part strength, while lower infill percentage decreases printing time. You can adjust infill percentage using the slider. It's crucial to note how infill affects print time.

## Part orientation

Printing time is affected by several factors:
1. Orientation of object. For example, rotating the object can drastically reduce printing time.
2. Removing unnecessary support.
3. Infill percentage.
Decreasing infill percentage in large parts significantly reduces printing time.

## Support type

Supports are created to support parts with large overhangs. There are two types of support:
1. Support type: From Build plate only
Support is created only from the bed to the supported area.
2. Support type: Normal
Support is created both from the bed plate and from the part itself to the supported area.
Supports may leave marks on the part after removal. Minimizing supported areas is ideal. Changing object orientation can sometimes eliminate the need for support. The software allows manual generation and removal of supports.

## Supports - Sharp corners facing the print bed

Ensure the part is oriented so there is a stable point to start printing, typically the largest flat surface area of the 3D model. If no flat spots are available, adjusting the model or dropping it inside the plate can create a stable starting point. Starting a print from a sharp corner can cause slicing software recognition issues. Adjusting z offset may resolve this.

## Raft

Using a raft on parts aids in easy part removal from the bed. The crucial aspect of the raft is the separation distance from the part. Modifying this distance affects part adherence to the raft.

## Thin walls and complex parts

Inspect thin wall models in the preview to identify potential gaps. Adjusting perimeters amount may resolve gaps between walls.

## Seam-line

Retraction at start and end points creates a seam line. Placing these points strategically on the object can minimize visual impact. Printing one object at a time reduces the number of retractions, resulting in a less visible seam-line.

## Key points

- Save settings changes as a new profile instead of updating default settings.
- Re-import the original .fff profiles if there are mistakes in settings.

# Step 7. Extruder advanced guide

## Know your printer - Extruder

This is a more technical tutorial and may require some knowledge about servicing 3D-Printers or other machines or devices like computers. The extruder tool of Manu Easy 3D printer is high precision CNC machined and has a full aluminum frame that is safe to use and easy to service and maintain. There are two sensors you have to watch out for while doing any service:
1. BLTouch sensor.
2. Hotend thermistor wire.
Handle them with care to avoid accidental damage. They may break if mishandled. Avoid pulling connectors from wires; always pull by holding the connector frame.

## Extruder Maintenance: Cleaning the nozzle

## Extruder Maintenance: Removing fan cover

To perform any service on the extruder, you have to remove the fan and the fan cover first. Service is recommended if any feeder problems occur (filament grinding) or every 6 months.

## Extruder Maintenance: Gear cleaning

There are no easily wearing parts in the extruder. Common services include:
1. Cleaning the gear of any dust or particles at least every 6 months or if any feeding errors occur.
2. In case of feeder errors, filament grinding may occur.

## Hot-End service

The Hot-End Packages are factory calibrated and assembled, eliminating the need for calibrations on the printer side. It is not recommended for users to open smaller components (like the tube or small nozzle) without special tools while the nozzle is hot. All hot-end packages are factory calibrated by Mehta Heino Industries.

## Extruder Maintenance: Changing the Hot-End package

## Extruder Maintenance: Changing the Hot-End package

## After changing the Hot-End: Changing beta value of heater

Beta value of heater will be provided with the heater. Access the UI from the computer, check the IP address from the screen, and connect in the same WiFi. Go to “System” tab -> Open Config.g -> Find the row “M906”. Locate the line M308 S1 P"e0temp" Y"thermistor" T100000 B**** C1.09016e-7 and change the B**** to the provided value.

## After changing the Hot-End: sensor calibration

Software requirement is to run PID calibration after changing the Hot-End. Open the console and send the command “M303 H1 S220”. Ensure the machine is at room temperature or maximum 40°C. The fan should be connected. The calibration is automatic and takes approximately 2 minutes. After it is ready, send command M500 to save the setting into the printer.

## Extruder features notes

## Manually removing filament from hotend

