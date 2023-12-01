## 1. First, Ensure the Correct Material Profile

- This tutorial covers essential steps to achieve successful prints efficiently.
- Assess the 3D model for specific features and activate slicer settings accordingly.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/4f92d114a940fa219a7245b20dc7ab61f4d8874a/Assets%20-%20Images%20and%20PDF/MHE3D_00012.png)

## 2. Infill Details

- The infill of an object impacts both printing duration and material strength.
- A higher infill percentage boosts part strength but extends printing time, while a lower percentage reduces the time required.
- The infill percentage can be adjusted using a slider.
- Understanding how infill affects print duration is crucial.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/4f92d114a940fa219a7245b20dc7ab61f4d8874a/Assets%20-%20Images%20and%20PDF/MHE3D_00011.png)

## 3. Part Orientation Impact

- Printing time is influenced by multiple factors:
    - Object orientation: Rotating the object can significantly decrease printing time.
    - Removing unnecessary support.
    - Infill percentage.
    - Reducing infill percentage in larger parts notably decreases printing duration.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/4f92d114a940fa219a7245b20dc7ab61f4d8874a/Assets%20-%20Images%20and%20PDF/MHE3D_00010.png)

## 4. Types of Supports

- Supports are essential for parts with significant overhangs. 
- Two main types of support are used:
    - Support type: From Build plate only
        - Support created solely from the bed to the supported area.
    - Support type: Normal
        - Support created from both the bed plate and the part itself to the supported area.
        - Removal may cause marks on the part. Minimize supported areas if possible.
        - Changing object orientation can sometimes eliminate the need for support.
        - The software allows manual generation and removal of supports.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/4f92d114a940fa219a7245b20dc7ab61f4d8874a/Assets%20-%20Images%20and%20PDF/MHE3D_00007.png)

## 5. Orientation for Printing

- It's crucial to orient the part to establish a stable starting point, usually the largest flat surface area of the 3D model.
- If unavailable, modifications in the model or placement inside the plate can create this stability.
- Avoid starting prints from sharp corners as slicing software recognition might be problematic.
- Adjusting the z-offset could resolve such issues.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/4f92d114a940fa219a7245b20dc7ab61f4d8874a/Assets%20-%20Images%20and%20PDF/MHE3D_00006.png)

## 6. Raft Utilization

- Employing a raft assists in the effortless removal of parts from the printing bed.
- The critical factor in raft usage is the separation distance between the part and the raft.
- Adjusting this distance directly impacts how firmly the part adheres to the raft.

## 7. Thin Walls and Complex Parts

- When working with thin wall models, use the preview function to check for potential gaps between walls.
- Often, adjusting the number of perimeters can help fill these gaps.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/4f92d114a940fa219a7245b20dc7ab61f4d8874a/Assets%20-%20Images%20and%20PDF/MHE3D_00003.png)

## 8. Seam-line

- Retractions at start and end points generate a seam line.
- Placing these points strategically on the object can minimize their visual impact.
- Printing one object at a time reduces the number of retractions, resulting in a less noticeable seam-line.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/4f92d114a940fa219a7245b20dc7ab61f4d8874a/Assets%20-%20Images%20and%20PDF/MHE3D_00008.png)

## 9. Key points

- Save any setting changes as a new profile rather than updating the default settings.
- Re-import the original .fff profiles in case there are mistakes in the settings.

![](https://github.com/mehtaheino/MANU-3D-Printer/blob/4f92d114a940fa219a7245b20dc7ab61f4d8874a/Assets%20-%20Images%20and%20PDF/MHE3D_00005.png)

