# Step 2. Connecting to Wi-Fi on MANU Easy 3D Printer 1.0

The MANU Easy 3D Printer 1.0 comes pre-assembled and factory calibrated with the Duet 2 Wifi Electronics board. To connect to Wi-Fi, follow these steps:

## Info

The printer communicates within the Local Area Network (LAN), ensuring a safe connection with no access to the wide area network (internet). It operates with .gcode files created using slicing software like Simplify3D, sent to the printer via Wi-Fi.

For this tutorial, you'll use the printer display and a computer connected to Wi-Fi.

## Connecting the Printer to Wi-Fi

1. Connect the printer to Wi-Fi by pressing the Console button on the display.
2. Check your Wi-Fi name (SSID) and password. The On-Screen-Keyboard is available in the display's right top corner (button 2). Click Shift to display more characters.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/2922dd506f1eb289416ea22b996e33eb50eecc52/Assets%20-%20Images%20and%20PDF/MHE3D_00044.jpg)

## Configuring the Wi-Fi

3. Type `M552 S0` and press ↵. This is necessary for the first-time setup or if there are network errors.
4. Enter the Wi-Fi network name and password using the command: M587 S"Wi-Fi network name" P"Wi-Fi password" and press ↵. For example, if your Wi-Fi network is XYZ with the password 12345, type: `M587 S"XYZ" P"12345"`
5. Type and send `M552 S1`, then press ↵. Wait while the printer connects to the network. The IP address will be displayed on the console.
6. If there was an error in typing the network name, delete saved Wi-Fi networks with `M588 S"*"` and press ↵. Start from the beginning (send when Wi-Fi is idle, `M552 S0`).

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/2922dd506f1eb289416ea22b996e33eb50eecc52/Assets%20-%20Images%20and%20PDF/MHE3D_00043.jpg)

## Connecting for the First Time

7. Confirm the printer is connected successfully and note the displayed IP address. Ensure the Wi-Fi name is correct, and your computer is on the same network.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/2922dd506f1eb289416ea22b996e33eb50eecc52/Assets%20-%20Images%20and%20PDF/MHE3D_00042.jpg)

## Connecting for the First Time (Continued)

8. The printer initially comes with Wi-Fi disabled (Wifi OFF) and no known networks. Check the IP address on the screen and connect to the same Wi-Fi. Go to the System tab.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/2922dd506f1eb289416ea22b996e33eb50eecc52/Assets%20-%20Images%20and%20PDF/MHE3D_00041.jpg)

## Open `Config.g`

9. Browse and click on the file named `Config.g`

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/2922dd506f1eb289416ea22b996e33eb50eecc52/Assets%20-%20Images%20and%20PDF/MHE3D_00035.png)

## Find the Row `M552`

10. Locate the row `M552 `at the beginning of the `Config.g` document.
11. Change the row to:
   - `M552 S1` to enable Wi-Fi by default (Recommended).
   - `M552 S0` to disable Wi-Fi by default.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/2922dd506f1eb289416ea22b996e33eb50eecc52/Assets%20-%20Images%20and%20PDF/MHE3D_00034.png)

## Wi-Fi Troubleshooting

**Note about 2.4 GHz Networking:**
* Most Wi-Fi routers automatically handle all devices.
* Some routers have separate SSIDs for 2.4 GHz and 5 GHz. Connect to the option without "_5G" because the printer uses a 2.4 GHz Wi-Fi module.
* The router usually doesn't need further configurations, and devices in both GHz ranges can communicate automatically.
* When using the M587 S"XYZ" P"12345" command, check and use capital letters in the SSID name.
* Maximum password length is 42 characters; if needed, shorten long SSID or password names.
* **For Wi-Fi networks without a password, use, for example, P"12345678".**

**Note:**
- The web server runs inside the printer and connects only to the local area network. It uses normal HTTP and does not have HTTPS enabled, which may show as "not secure" in browsers like Chrome.

That completes the process of connecting your MANU Easy 3D Printer 1.0 to Wi-Fi.