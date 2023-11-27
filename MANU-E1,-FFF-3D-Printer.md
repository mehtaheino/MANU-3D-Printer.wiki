# Step 1. Unboxing

After receiving the package, make sure that you are opening the box the correct way. There is shipping labels and a warning sticker on the package.

Place the package on the floor and cut open the tape on top.

The package contains on top all the accessories, and below them, the printer.-

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00005.jpg)

## Accessories

Included in the box:
1. Power supply
2. Extra Hot-end package
3. Power cord
4. Bowden tube
5. Spool holder
6. Stylus (for easier touch screen operation)
7. Hex key set
   a. 1.5mm
   b. 2mm
   c. 2.5mm
   d. 3mm (used to remove fan cover and hotend)
8. Side Cutters (for cleaning filament end and support materials)
9. Spatula set (for removing printed parts & cleaning build plate)
10. Brush set
    a. Nylon brush: for cleaning extruder motor gear and inside the machine
    b. Brass brush (Black): for normal nozzle cleaning, and extruder gear in difficult cases
    c. Stainless steel brush (Grey color): for challenging nozzle cleaning
11. Two build plates
    - Standard Manu Easy Acrylic Build Plate suitable for printing PLA filament
12. Top plate (recommended for better machine warmth and stability during printing)
+ Two spools of PLA filament (diameter 1.75mm)

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/5f7a4d4f17991b0a0a7d9201bfdd1379ac40257c/Assets%20-%20Images%20and%20PDF/MHE3DP1Accessories.png)

## Opening the first layer of the box

1. Collect the accessories[1.]
2. Lift out the top cover foam[2.]

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00001.jpg)

## Lift out the printer

The printer frame has packaging foam with cutouts [1.], carry handle holes [2.], and areas where it's possible to grab the machine and pull it out without removing the foam pieces [3.]. It's recommended to have two people help with lifting it out as it weighs close to 30kg.

Note about packaging: Save the product packaging and protective foams in case of warranty services.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00003.jpg)

## Install the top cover and the bowden tube.

Place the top cover [1.] on the top of the printer. It helps to stabilize the print temperature and improves print quality. Install bowden tube into hole the quick connector at side of printer [2.] and on the extruder arm inside the printer [3.].

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00006.jpg)

## Install the filament spool

Thread the spool holder [1.] by hand into hole [2.] with medium tightness. Place a filament spool [3.] on the filament holder so that the filament [4.] can safely move from the spool to the inlet. Ensure the rotation side is as pictured; it's crucial for the spool to unwind freely without twisting. Push the filament into the tube as far as it can go freely.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00002.jpg)

## Connecting power

Connect your power plug [2.] to receptacle [1.] with the flat side facing the back of the printer. Press the power switch [3.] to turn on the machine. To turn off the power, press the switch to the off-position [4.]. When removing the power plug, ensure to pull it from the connector frame, not from the wire (it has a strain relief safety lock).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00007.jpg)

## Next steps

Now that the printer is powered up, we're ready to use the touchscreen to set up Wi-Fi and load the filament (followed by the next steps).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/30e5df4b5916f2330b94673c30d4beb515a284a7/Assets%20-%20Images%20and%20PDF/MHIME3D_00004.jpg)

# Step 2. How to connect to Wi-Fi?

## Info

MANU Easy 3D Printer 1.0 comes ready assembled and factory calibrated with Duet 2 Wifi Electronics board. To connect, you'll need any PC, Mac, or Linux computer with a web browser and a Wi-Fi network. All communication occurs within the Local Area Network. There is no connection to the wide area network (internet), ensuring safety during use. The printer operates with .gcode files created using slicing software (Simplify3D) and sent to the printer via a Wi-Fi connection.

For this tutorial, we need to use the printer display and computer which is connected to the wifi.

## Connecting the printer to Wi-Fi

To connect the printer to a Wi-Fi network, press the Console button on the display. You'll need to input your Wi-Fi name (SSID) and password. The On-Screen-Keyboard can be accessed by tapping the right top corner of the display (button 2). Once the keyboard appears, you can click the Shift button to display additional characters.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/5f7a4d4f17991b0a0a7d9201bfdd1379ac40257c/Assets%20-%20Images%20and%20PDF/OHMHE3DP1Connecting%20the%20printer%20to%20Wi-Fi.png)

## Configuring the Wi-Fi

To configure the Wi-Fi, follow these steps:

1. Type in M552 S0 and press ↵. (Note: Required for the first-time use if the printer is already connected or is giving a network error.)
2. Type in the Wi-Fi network name and password using the format: M587 S"Wi-Fi network name" P"Wi-Fi password" and press ↵. For instance, if your Wi-Fi network name is XYZ and password is 12345, type: M587 S"XYZ" P"12345" and press ↵.
3. Finally, type and send M552 S1 and press ↵ to connect. Wait for a moment while it establishes the network connection. The printer will display its IP address in the console. If there was a mistake while typing the network name, you can delete all saved Wi-Fi networks with M588 S"*" and pressing ↵ and start again (note: it should be sent when the Wi-Fi is idle, M552 S0).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/5f7a4d4f17991b0a0a7d9201bfdd1379ac40257c/Assets%20-%20Images%20and%20PDF/OHMHE3DP1Configuring%20the%20Wi-Fi.png)

## Connecting for the first time

First, ensure the printer is successfully connected and note down the IP address displayed. Verify that the Wi-Fi name is correct and your computer is connected to the same network.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/5f7a4d4f17991b0a0a7d9201bfdd1379ac40257c/Assets%20-%20Images%20and%20PDF/OHMHE3DP1Connecting%20first%20time.png)

The printer comes with Wi-Fi disabled (Wi-Fi OFF) and without any known networks. Check the IP address from the screen and connect to the same Wi-Fi. Go to the System tab.
(Picture 5 Note: The web server operates within the printer and only connects to the local area network. The connection is normal HTTP and does not have HTTPS enabled. Therefore, it may show as not secure in browsers like Chrome (as shown in the picture).)

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/5f7a4d4f17991b0a0a7d9201bfdd1379ac40257c/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Connecting%20first%20time.png)

## Open Config.g

Browse and click on another file named Config.g.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/94dde86da3d1c739e08963030023340839af2895/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Open%20Config.g_1.png)

## Find the line M552

Locate the line M552 at the beginning of the config.g document. Modify the line to:
- M552 S1 to enable Wi-Fi by default (Most Recommended).
- M552 S0 to disable Wi-Fi by default.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/8385644cf23319d1b28f3b27931e40b58492be7d/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Find%20the%20row%20M552.png)

## Wi-Fi troubleshooting

Note regarding 2.4 GHz networking:
- In most cases, Wi-Fi routers automatically handle all devices.
- However, in some instances, the Wi-Fi router may have two separate network names (SSID). In such cases, ensure connecting to the option without "_5G" in the name because the printer has a 2.4 GHz Wi-Fi module and cannot connect to a 5 GHz Wi-Fi network.
- Typically, the router doesn't require any configurations afterward, and devices in the 2.4 GHz and 5 GHz range can communicate automatically in the local area network.
- Note about the M587 S"XYZ" P"12345" command:
  - Remember to check and use capital letters if any are present in the SSID name.
  - Maximum password length: The current display on-screen-keyboard version allows a maximum command length of 42 characters. If your SSID name or password is very long, it may be necessary to shorten them.
  - For Wi-Fi networks without a password, use, for example, P"12345678" instead for the password.

# Step 3. Simplify3D

## Install Simplify3D

ーAfter login, Download latest software Version from here.
ーInstall simplify3D software
ーOpen the software.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/e496368ba791d41461ff7b221b8bdd6282f2d070/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Install%20Simplify3D.png)

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/47808bc38e21f0058accfe13d71a58456b029eea/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Simplify3D.png)

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/b498a2a47ed2980d9d3d12ea853032d1f8d58f34/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Simplify3D%20First%20Page.png)

## Download Material Printing Profiles (.fff files)

Ensure you download the latest profiles from https://wiki.mehtaheino.com/manu-easy-1-0.

Download the profile corresponding to the material you intend to print with.

The Manu Easy 3D Printer currently supports Cura and Simplify3D Software.

For Simplify3D, navigate to the folder and download the .fff profiles for the specific material.

Ensure you select and use the appropriate profile corresponding to the filament you are using.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/10b17473076139d1262a9a4e0f9680aad0e87ab2/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Download%20Material%20Printing%20Profiles%20(.fff%20files).png)

## Import Material slicing profile (FFF)

- Click on “Import FFF profile”.
- Select the downloaded profile and import it.

IMPORTANT:
Ensure you use the correct slicing profile. Using the wrong profile might lead to printer crashes and could potentially damage your 3D print or the printer itself.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/10b17473076139d1262a9a4e0f9680aad0e87ab2/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Import%20Material%3Fslicing%20profile.png)

## Import your STL file

- Press the Import button to bring in your STL file.
- Locate your file and open it.
- The model will appear on the main page of Simplify3D.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/10b17473076139d1262a9a4e0f9680aad0e87ab2/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Import%20your%20STL%20file.png)

## Choose the profile

- Edit process 1

- > Add a process if there are none.
- > Simplify3D processes allow changing settings during printing (refer to the advanced tutorial).

- Select Profile

- > Choose the profile corresponding to the material you are using.
- > If you make changes like disabling/enabling supports, click “Update Profile” to save the changes.

IMPORTANT:
Double-check that you've selected the correct profile. Using the wrong profile can potentially damage your print or printer!

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/10b17473076139d1262a9a4e0f9680aad0e87ab2/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Choose%20the%20profile.png)

## Profile setting

- Enable support if your model has overhangs exceeding 50 degrees.
- Adjust the infill percentage if necessary.
- Press OK to proceed.

_If you require customizing settings, click “Show Advanced”. Some common modifications include Support type: Everywhere or Build platform only. Increasing perimeter (wall) count can enhance strength. Refer to the advanced tutorial for more information._

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/10b17473076139d1262a9a4e0f9680aad0e87ab2/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Profile%20setting.png)

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/10b17473076139d1262a9a4e0f9680aad0e87ab2/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Profile%20setting2.png)

## Save g-code

- Review your model using the preview:
> Examine your model layer by layer.
> Slide the layers bar at the bottom to inspect individual layers and troubleshoot any issues.

- Select "Toolpaths to Disk".
- Save the generated g-code file.
- Later, this g-code file will be sent to the printer.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/10b17473076139d1262a9a4e0f9680aad0e87ab2/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Save%20g-code.png)

## How 3D Printing Works?

1. Create 3D Model
   - Utilize CAD software (e.g., Autodesk Fusion 360, Solidworks) to design the 3D model in STL file format. Alternatively, download ready-made 3D models from platforms like thingiverse.com, grabcad.com.

2. Slicing 3D Model
   - Import the STL file into slicing software for preparation (gcode generation, movement commands) compatible with the 3D Printer.

3. 3D Printing
   - Load the prepared gcode file onto the 3D Printer and initiate the printing process.

4. 3D Model ready to use
   - Remove the printed part from the machine. Post-processing might be needed based on the part's geometry (e.g., support removal).


## About the slicing process

Additive manufacturing, commonly known as 3D printing, has been steadily evolving since 1984. Charles (Chuck) Hull invented it in 1983, enabling the printing of three-dimensional objects from digital data. 3D printing, or additive manufacturing, constructs three-dimensional solid objects from a digital file. It employs additive processes wherein an object is built by depositing successive 2D layers of materials, layer by layer, until the entire object is formed. Each layer represents a thinly sliced horizontal cross-section of the final object. To visualize it, 3D printing is akin to creating a loaf of bread in reverse. Instead of baking a whole loaf and then slicing it, as a baker does, it involves baking individual slices and assembling them into a complete loaf. In 3D printing, an object is created from numerous tiny slices, assembled slice by slice.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/dd962a71359c32f9104d1c38f2b7f450af65662a/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_IAbout%20the%20slicing%20process.png)

## About Creating STL files

- You can export 3D Models to .STL file format using various 3D Modeling software like Solidworks.
- It's crucial to verify the STL export file properties, including angular tolerances and deviation (recommended: 0.05mm deviation and 3 degrees or less for high-quality parts).
- Alternatively, ready-made STL files can be directly downloaded from free websites like thingiverse.com, grabcad.com, myminifactory.com.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/dd962a71359c32f9104d1c38f2b7f450af65662a/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_About%20Creating%20STL%20files.png)

# Step 4. First print on MANU Easy

## Info

Requirements:
1. Filament spool with a 1.75mm diameter (PLA filament included with the printer)
2. Build plate suitable for the material (Acrylic build plate provided with the printer)
   2.1. Different materials require specific build plates.
   2.2. Acrylic build plate suitable for PLA (most common printing material).
3. Slicing software capable of generating gcode files from STL 3D models (Simplify3D – Recommended)
4. Correct material profile for the slicing software (.fff file for Simplify3D; .fff contains settings for the printers & printing materials)
5. Wi-Fi setup ready to send or upload gcode files to the 3D printer

## Inserting the build plate

The Manu Easy 3D Printer features a self-calibrating build platform.
Prints are conducted on plastic plates, and it's crucial to use the correct plate compatible with the filament.
For PLA prints, utilize the Acrylic build plate provided with the printer.
Never start a print without inserting the build plate, as it may lead to machine crashes.
Ensure the plate is clean and free from any protective film or residual prints (the supplied plates are ready to use out of the box).

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/d1e771405b489b4f32cc7c21ee9945f8fb327904/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Inserting%20the%20build%20plate.png)

## Prepare filament spool

Inspect the filament wire end.
If deformed, trim the deformed part at the end for smoother loading (sidecutters are included).
Although it's highly recommended to clean the nozzle end before loading, ensure it smoothly moves through the Teflon tube without excessive force during insertion.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/d1e771405b489b4f32cc7c21ee9945f8fb327904/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Prepare%20filament%20spool.png)

## Loading the spool

Ensure the filament spool is correctly seated, following the indicated image.
Check for any tangling or twisting.
Ensure the spool unwinds toward the back for proper functionality.
Push the filament into the Teflon tube until it reaches the tube's end.
There are currently two methods for loading filament:
- Use the display to run the extruder motor.
- Manually insert the filament.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/deb06095e7c716fac0d6ae43307d567df29a29cc/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Loading%20the%20spoolFirst%20make.png)

## Preheat the machine

The nozzle needs to be preheated before inserting filament.
Use the shortcut [1] on the printer display to heat the nozzle to 200 degrees.

_Remember, avoid touching the hot nozzle!_

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/deb06095e7c716fac0d6ae43307d567df29a29cc/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Preheat%20the%20machine.png)

## Insert the filament (display)

After the nozzle has preheated:

● [1] Activate the extruder motor from the display.
● [2] Slightly push the filament by hand to assist the motor in grabbing it (you'll feel it being slowly pulled in).
● [3] Click the 'Extrude 10mm' button 3-4 times until filament comes out of the nozzle (check inside the machine).
   
Ensure the extruded filament matches the spool color. Now the nozzle is filled with the new material and ready for printing.

_Note: After loading, gently pull the filament string from inside the machine. Avoid touching the hot nozzle! Use a soft brass brush (included) to clean the nozzle if it's dirty._

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/deb06095e7c716fac0d6ae43307d567df29a29cc/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Insert%20the%20filament%20(display).png)

## Insert the filament (Manually)

This method is useful for quick filament changes.
After preheating the nozzle, you can manually control the filament.

_Manually operate the toolhead (arm) to insert or remove the filament by turning the lever [1]. This releases the filament, enabling manual push or pull [2]._

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/f0ae9323535beb5855eef80950b47564f783b7c6/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Insert%20the%20filament%20(Manually).png)

## Starting the first print

Now that the filament is loaded and the printing bed is inserted, you can initiate your first print.
[1] Click "upload and start," then navigate to the print file and send it.
[2] Alternatively, there are preloaded sample prints available on the printer accessible through the web user interface. Go to the jobs tab and look for the ready samples folder.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/f0ae9323535beb5855eef80950b47564f783b7c6/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Starting%20the%20first%20print.png)

## Inspecting first layer and proper starting

It's advisable to inspect the initial layers to ensure they start smoothly without any issues.
The printer typically cleans the nozzle in the corner of the plate before starting [1].
The first layer should resemble the image shown on the right [2].
If there's no material extruding, double-check the filament loading process.

_If problems persist, don't hesitate to reach out to support@mehtaheino.com for assistance._

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/f0ae9323535beb5855eef80950b47564f783b7c6/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Inspecting%20first%20layer%20and%20proper%20starting.png)

## Removing the part

When removing the part, it's essential to:

1. Avoid excessive bending of the plate.
2. Exercise caution to prevent any injuries during removal.

The part is printed on a raft layer, which significantly aids in the removal process and is compatible with almost any printing filament. Once the print is completed, carefully flex the plate to check if the part detaches automatically. If it doesn't, use the provided spatula tools to gently separate the first layer from the plate.

After removal, thoroughly clean any residual plastic from the plate. Reinsert the plate, and it's ready for the next print.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/f0ae9323535beb5855eef80950b47564f783b7c6/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Removing%20the%20part.png)

# Step 5. Material selection guide

## Different types of filaments

There are currently three main groups of filament supported in the Manu Easy 3D Printer:
- PLA
- Polypropene
- Thermoplastic Urethanes
- PETG

The extruder design enables the efficient printing of fiber-reinforced special filaments. Additionally, the use of plastic build plates guarantees the prevention of first layer issues through the proper combination of plate material and filament, even when dealing with the most challenging printing materials.

## Top facts about the Manu Easy 3D Printer

The first layer relies on an accurate co-polymerization reaction between the filament and the bed. Accurately adjusting the first layer temperature ensures the ideal adhesion of the part. No tape or glue is needed during printing, ensuring consistent results without any additional effort. With no heated bed, the printing process generates very few fine particles in the air.

## Selecting the right combination of material, build plate & nozzle

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/ba6f5ee02824aaec877787ac31fcd7e1d96d6057/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Selecting%20the%20right%20combination%20of%20material%2C%20build%20plate%20%26%20nozzle.png)

# Step 6. Slicing best practices / Generating Gcode

## First, Ensure the Correct Material Profile

This tutorial covers essential steps to achieve successful prints efficiently. It's essential to assess the 3D model for specific features and activate slicer settings accordingly.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/9e15f02e63bb47247acbcf5280320e08f45632ba/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_First%20make%20sure%20you%20have%20the%20right%20profile%20for%20your%20material.png)

## Infill Details

The infill of an object impacts both printing duration and material strength. A higher infill percentage boosts part strength but extends printing time, while a lower percentage reduces the time required. The infill percentage can be adjusted using a slider. Understanding how infill affects print duration is crucial.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/e86f94a7adeb1e9c205646ff17c4f46e79505f18/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Infill.png)

## Part Orientation Impact

Printing time is influenced by multiple factors:

1. Object orientation: Rotating the object can significantly decrease printing time.
2. Removing unnecessary support.
3. Infill percentage.

Reducing infill percentage in larger parts notably decreases printing duration.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/8e7b0f7b686538b70e9d952bf7226c644ed33b47/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Part%20orientation.png)

## Types of Supports

Supports are essential for parts with significant overhangs. Two main types of support are used:

1. Support type: From Build plate only
   - Support created solely from the bed to the supported area.

2. Support type: Normal
   - Support created from both the bed plate and the part itself to the supported area.
   - Removal may cause marks on the part. Minimize supported areas if possible.
   - Changing object orientation can sometimes eliminate the need for support.
   - The software allows manual generation and removal of supports.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/8e7b0f7b686538b70e9d952bf7226c644ed33b47/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Support%20type.png)

## Orientation for Printing

It's crucial to orient the part to establish a stable starting point, usually the largest flat surface area of the 3D model. If unavailable, modifications in the model or placement inside the plate can create this stability. Avoid starting prints from sharp corners as slicing software recognition might be problematic. Adjusting the z-offset could resolve such issues.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/8e7b0f7b686538b70e9d952bf7226c644ed33b47/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Supports%20-%20Sharp%20corners%20facing%20the%20print%20bed.png)

## Raft Utilization

Employing a raft assists in the effortless removal of parts from the printing bed. The critical factor in raft usage is the separation distance between the part and the raft. Adjusting this distance directly impacts how firmly the part adheres to the raft.



## Thin Walls and Complex Parts

When working with thin wall models, use the preview function to check for potential gaps between walls. Often, adjusting the number of perimeters can help fill these gaps.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/8e7b0f7b686538b70e9d952bf7226c644ed33b47/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Raft.png)

## Seam-line

Retractions at start and end points generate a seam line. Placing these points strategically on the object can minimize their visual impact. Printing one object at a time reduces the number of retractions, resulting in a less noticeable seam-line.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/8e7b0f7b686538b70e9d952bf7226c644ed33b47/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Thin%20walls%20and%20complex%20parts.png)

## Key points

- Save any setting changes as a new profile rather than updating the default settings.
- Re-import the original .fff profiles in case there are mistakes in the settings.

![](https://github.com/mehtaheino/MANU-3DPrinter-Documentation/blob/8e7b0f7b686538b70e9d952bf7226c644ed33b47/Assets%20-%20Images%20and%20PDF/OHMHE3DP1_Key%20points.png)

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

