# Installing Simplify3D

Follow these steps to set up Simplify3D for your MANU Easy 3D Printer 1.0:

## 1. **Download and Install Simplify3D:**
   - Log in and download the latest Simplify3D software version [here](Link_to_Simplify3D).
   - Install the Simplify3D software.
   - Open the installed software.
  
## 2. **Download Material Printing Profiles (.fff files):**
   - Download the latest version of profiles from [here](https://wiki.mehtaheino.com/manu-easy-1-0).
   - Choose the profile for the material you plan to print.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/28e2dd5c7d918a3dcaf00e675ec538c9d17ebc4e/Assets%20-%20Images%20and%20PDF/MHE3D_00032.png)

## 3. **Import Material Slicing Profile (FFF):**
   - Click on "Import FFF profile."
   - Choose the downloaded profile and import it.
   - Ensure you use the correct slicing profile to avoid potential printer issues.

   ![](https://github.com/mehtaheino/MANU-3D-Printer/blob/28e2dd5c7d918a3dcaf00e675ec538c9d17ebc4e/Assets%20-%20Images%20and%20PDF/MHE3D_00028.png)

## 4. **Import Your STL File:**
   - Press the Import button to import your STL file.
   - Locate your file and open it.
   - The model will appear on the main page of Simplify3D.

    ![](https://github.com/mehtaheino/MANU-3D-Printer/blob/28e2dd5c7d918a3dcaf00e675ec538c9d17ebc4e/Assets%20-%20Images%20and%20PDF/MHE3D_00029.png)

## 5. **Choose the Profile:**
   - Edit process 1.
   - Add a process if none exists.
   - Simplify3D processes can modify settings during printing (see advanced tutorial).
   - Select the profile for the material you are printing.
   - If you make changes, like disabling/enabling supports, click "Update Profile" to save them.
   - Ensure you have the correct profile to avoid print or printer damage.

   ![](https://github.com/mehtaheino/MANU-3D-Printer/blob/28e2dd5c7d918a3dcaf00e675ec538c9d17ebc4e/Assets%20-%20Images%20and%20PDF/MHE3D_00030.png)

## 6. **Profile Settings:**
   - Enable support for overhangs exceeding 50 degrees.
   - Set the infill percentage if needed.
   - Press OK to continue.
   - For more customization, click "Show Advanced," allowing modifications such as Support type and Perimeters (walls) count.

   ![](https://github.com/mehtaheino/MANU-3D-Printer/blob/28e2dd5c7d918a3dcaf00e675ec538c9d17ebc4e/Assets%20-%20Images%20and%20PDF/MHE3D_00026.png)

## 7. **Save G-Code:**
   - Check your model on preview.
   - Examine layer by layer using the layers bar to troubleshoot.
   - Choose "Toolpaths to Disk."
   - Save the created G-code.
   - Later, send the G-code file to the printer.

   ![](https://github.com/mehtaheino/MANU-3D-Printer/blob/28e2dd5c7d918a3dcaf00e675ec538c9d17ebc4e/Assets%20-%20Images%20and%20PDF/MHE3D_00024.png)

## 8. **Understanding 3D Printing Process:**
   - **Create 3D Model:**
     - Use CAD software like Autodesk Fusion 360 or Solidworks to create a 3D model.
     - Download ready 3D models from platforms like thingiverse.com or grabcad.com.

   - **Slicing 3D Model:**
     - Import the STL file into slicing software to prepare G-code and movement commands for the 3D Printer.

   - **3D Printing:**
     - Browse the G-code file and click to print.

   - **3D Model Ready to Use:**
     - After printing, remove the part from the machine. Post-processing may be required depending on geometry, especially for supports.

   ![](https://github.com/mehtaheino/MANU-3D-Printer/blob/28e2dd5c7d918a3dcaf00e675ec538c9d17ebc4e/Assets%20-%20Images%20and%20PDF/MHE3D_00022.png)

## 9. **About the Slicing Process:**
   - Additive manufacturing, or 3D printing, allows the creation of three-dimensional objects from digital data.
   - The process involves laying down successive 2D layers of materials until the object is formed.
   - Think of it as creating a loaf of bread in reverse, building slice by slice.

## 10. **Creating STL Files:**
   - Export 3D models in .STL file format from 3D modeling software.
   - Check export file properties, ensuring recommended values for high-quality parts (0.05mm deviation and 3 degrees or less).
   - Alternatively, download ready STL files from free websites like thingiverse.com, grabcad.com, or myminifactory.com.

