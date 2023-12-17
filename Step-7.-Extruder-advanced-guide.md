## 1. Know your printer - Extruder

- The extruder tool of the Manu Easy 3D printer is a high precision CNC machined component with a full aluminum frame, making it safe to use and easy to service and maintain.
- During any servicing, pay attention to two sensors:
    - BLTouch sensor.
    - Hotend thermistor wire.
- Handle these sensors with care to avoid accidental damage as they may break if mishandled.
- Avoid pulling connectors from wires; always pull by holding the connector frame.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00068.jpg)

## 2. Extruder Maintenance: Cleaning the nozzle

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00067.jpg)

## 3. Extruder Maintenance: Removing Fan Cover

- To perform any service on the extruder, start by removing the fan and the fan cover.
- Service is advisable if any feeder problems occur, like filament grinding.
- It's also recommended as routine maintenance every 6 months.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00066.jpg)

## 4. Extruder Maintenance: Gear Cleaning

- Clean the gear regularly to remove dust or particles, at least every 6 months or during feeding errors.
- Feeder errors leading to filament grinding indicate the need for gear cleaning.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00065.png)

## 5. Hot-End Service

- The Hot-End Packages come factory calibrated and assembled, eliminating the need for calibrations on the printer side.
- It's not recommended for users to open smaller components (like the tube or small nozzle) without special tools while the nozzle is hot.
- All hot-end packages are factory calibrated by Mehta Heino Industries.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00064.png)

## 6. Extruder Maintenance: Changing the Hot-End package

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00063.png)

## 6.1. Extruder Maintenance: Changing the Hot-End package

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00062.png)

## 7. After Changing the Hot-End: Changing Beta Value of Heater

- The beta value for the heater will be provided with the new heater.
- Access the UI from your computer.
- Check the IP address displayed on the screen and connect your computer to the same WiFi network.
- Navigate to the "System" tab.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00061.png)


## 8. Open Config.g

- Browse and click other file named Config.g

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00060.png)
 
## 9. Changing Beta Value of Heater

1. Find the row starting with "M906" from the beginning of the page.
2. Look for the line: "M308 S1 P"e0temp" Y"thermistor" T100000 B**** C1.09016e-7".
3. Change the "B****" value to the provided value for the beta value of the heater.
4. The specific beta value for the heater will be provided along with the hotend.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00059.png)

## 10. After Changing the Hot-End: Sensor Calibration

1. Run PID calibration after changing the Hot-End due to software requirement.
2. Temperature fluctuations of ±5°C or more might occur if calibration is inaccurate.
3. Open the console and execute the command: "M303 H1 S220".
4. Initiate calibration when the machine is at room temperature or maximum 40°C.
5. Ensure the fan is connected to the machine; software will automatically balance its effect.
6. The calibration process is automated and lasts approximately 2 minutes.
7. Upon completion, use the command "M500" to save the settings into the printer.

## 11. Extruder features notes

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00058.png)

## 12. Manually removing filament from hotend

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/9a12ba2f4efae44fde89e0b526c36e854c50c9c2/Assets%20-%20Images%20and%20PDF/MHE3D_00057.png)







