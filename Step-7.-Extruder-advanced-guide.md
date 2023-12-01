## 1. Know your printer - Extruder

- The extruder tool of the Manu Easy 3D printer is a high precision CNC machined component with a full aluminum frame, making it safe to use and easy to service and maintain.
- During any servicing, pay attention to two sensors:
    - BLTouch sensor.
    - Hotend thermistor wire.
- Handle these sensors with care to avoid accidental damage as they may break if mishandled.
- Avoid pulling connectors from wires; always pull by holding the connector frame.

## 2. Extruder Maintenance: Cleaning the nozzle

## 3. Extruder Maintenance: Removing Fan Cover

- To perform any service on the extruder, start by removing the fan and the fan cover.
- Service is advisable if any feeder problems occur, like filament grinding.
- It's also recommended as routine maintenance every 6 months.

## 4. Extruder Maintenance: Gear Cleaning

- Clean the gear regularly to remove dust or particles, at least every 6 months or during feeding errors.
- Feeder errors leading to filament grinding indicate the need for gear cleaning.

## 5. Hot-End Service

- The Hot-End Packages come factory calibrated and assembled, eliminating the need for calibrations on the printer side.
- It's not recommended for users to open smaller components (like the tube or small nozzle) without special tools while the nozzle is hot.
- All hot-end packages are factory calibrated by Mehta Heino Industries.

## 6. Extruder Maintenance: Changing the Hot-End package
## 6.1. Extruder Maintenance: Changing the Hot-End package

## 7. After Changing the Hot-End: Changing Beta Value of Heater

- Access the UI from the computer using the IP address displayed on the screen.
- Connect to the same WiFi network as the printer.
- Navigate to the "System" tab.
- Open the Config.g file.
- Look for the line starting with "M906."
- Find the row containing the setting: "M308 S1 P"e0temp" Y"thermistor" T100000 B**** C1.09016e-7".
- Replace the "B****" value with the provided beta value for the heater.

## 8. After Changing the Hot-End: Sensor Calibration

- Ensure the software requirement necessitating PID calibration after Hot-End alteration.
- Open the console and input the command: "M303 H1 S220".
- Confirm the machine's temperature is at room level or maximum 40°C.
- Ensure the fan is connected and operational.
- The calibration process is automatic and takes about 2 minutes.
- Once calibration is complete, send the command "M500" to save the settings into the printer.

## 9. Extruder features notes

## 10. Manually removing filament from hotend






