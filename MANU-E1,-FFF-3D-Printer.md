# Step 1. Unboxing

After receiving the package, make sure that you are opening the box the correct way. There is shipping labels and a warning sticker on the package.

Place the package on the floor and cut open the tape on top.

The package contains on top all the accessories, and below them, the printer.-

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00005.jpg)

## Accessories

Included in the box
1. Power supply
2. Extra Hot-end package
3. Power cord
4. Bowden tube
5. Spool holder
6. Stylus
Can be used to operate the touch screen more
easily
8. Hex key set
a. 1.5mm
b. 2mm
c. 2.5mm
d. 3mm (used to remove fan cover and hotend)
9. Side Cutters
Used to clean the filament (end of spool) and
clean support materials from the printed parts
10. Spatula set
Used to remove printed parts & cleaning the
build plate
11. Brush set
a. Nylon brush: cleaning extruder motor gear and
inside the machine
b. Brass brush (Black): Cleaning nozzle in normal
cases. Cleaning extruder gear in difficult cases.
c. Stainless steel brush (Grey color): Cleaning nozzle
in difficult cases.
12. Two build plates
The standard Manu Easy Acrylic Build Plate
suitable for printing PLA filament
13. Top plate
Recommended to use to keep the machine more
warm and stable during printing
+Two spools of PLA filament (diameter 1.75mm)

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00009.jpg)
![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00008.jpg)

## Opening the first layer of the box

1. Collect the accessories[1.]
2. Lift out the top cover foam[2.]

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00001.jpg)

## Lift out the printer

The printer frame has packaging foam has cutouts [1.] carry handle holes [2.], and the from where its possible to grab the machine and pull it out without pulling out the foam pieces[3.]. It's recommended to have two people to help with lifting out as it weighs close to 30kg.

Note about packaging: Save the product packaging and protection foams in case of guarantee services.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00003.jpg)

## Install the top cover and the bowden tube.

Place the top cover [1.] on the top of the printer. It helps to stabilize the print temperature and improves print quality. Install bowden tube into hole the quick connector at side of printer [2.] and on the extruder arm inside the printer [3.].

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00006.jpg)

## Install the filament spool

Thread the spool holder[1.] by hand into hole [2.] with a medium tight force. Place a filament spool [3.] on the filament holder so that filament [4.] can make its way safely from the spool to the inlet. Make sure the rotation side is as pictured because it is very important that the spool unwinds freely without twisting. Push filament in the tube as far as it goes freely.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00002.jpg)

## Connecting power

Connect your power plug [2.] on receptacle [1.] facing flat side toward the back of printer. Press the power switch [3.] to turn on the machine. To turn off power, just press the switch in off-position [4.]. To remove the power plug make sure to pull it from the connector frame, not from wire (it has a strain relief safety lock).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00007.jpg)

## Next steps

Now the printer is powered up and we are ready to use the touchscreen to setup Wi-Fi and to load the filament (next steps).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00004.jpg)

# Step 2. How to connect to Wifi?

## Info

MANU Easy 3D Printer 1.0 comes ready assembled and factory calibrated with Duet 2 Wifi Electronics board, To be able to connect you need any PC, Mac or Linux computer with a web browser and a wifi network. All communication is done inside Local Area Network. There is no connection to the wide area network (internet) so it is safe to use. The printer works with .gcode files that are created with slicing software (Simplify3D) and sent to the printer via Wi-Fi connection.

(Picture 1)

For this tutorial, we need to use the printer display and computer which is connected to the wifi.

## Connecting the printer to Wi-Fi

Connect the printer to Wi-Fi network by pressing the Console-button on display You will need to check your Wi-Fi name (SSID) and password. The display’s right top corner (button 2) will show the On-Screen-Keyboard. From the opened screen you can click Shift-button to display more characters.

(Picture 2)

## Configuring the Wi-Fi

First type in M552 S0 and press ↵. Note: First time use only, required if the printer is already connected or is giving network error. Next, type in the Wi-Fi network name and password as follows: M587 S”Wi-Fi network name” P”Wi-Fi password” and press ↵. If, for example, your Wi-Fi network name is XYZ and password is 12345, type in: M587 S”XYZ” P”12345” and press ↵. Finally type in and send M552 S1 and press ↵. Wait for a moment while it connects to the network. The printer will then display its IP-address in the console. If there was mistake while typing the network name, you can delete all the saved Wi-Fi networks with M588 S”*” and pressing ↵ and starting from beginning again (note, it has to be sent when wifi is idle, M552 S0).

(Picture 2)

## Connecting first time

First check that printer is connected successfully and note down the IP address given in the display. Make sure that the wifi name is correct and computer is connected to the same network

(Picture 3,4 Network selected in Windows 10)

## Connecting first time

The printer comes with wifi disabled (Wifi OFF) and without any known networks. Check the IP address from screen and connect in the same wifi. Go to System tab->

(Picture 5 Note: The web server is running inside the printer and is only connecting to the local area network. The connections is normal HTTP and does not have HTTPS enabled. Therefore it may show not secure in browsers like Chrome (in picture))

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

# Simplify3D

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