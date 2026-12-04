# EX.No.2.1  CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date:04-12-2026

## AIM
To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE
To create this 3D camera-like solid model in Autodesk Fusion 360, follow this step-by-step procedure based on the dimensions in the isometric drawing:

### 1. Create the Main Rectangular Body

1. Click Create Sketch and select the Front (XZ) Plane.
2. Select Create > Rectangle > Center Rectangle (or 2-Point Rectangle).
3. Draw a rectangle measuring 100 mm (length) by 60 mm (height) and click Finish Sketch. (Note: The total height is 60 mm, though the upper 10 mm section is marked separately on the right side).
4. Select Extrude (`E`), choose the rectangular profile, set the distance to 30 mm (depth/width), and click OK.

 ### 2. Create the Front Cylindrical Lens

1. Click Create Sketch and select the front flat face (100 mm × 60 mm) of the main rectangular block.
2. Select Create > Circle > Center Diameter Circle.
3. Place the center at the midpoint of the front face (50 mm from the left/right edges, 30 mm from the top/bottom edges) and enter a diameter of **50 mm** ($\varnothing 50$).
4. Click Finish Sketch.
5. Select Extrude (`E`), select the circle profile, set the extrusion distance to 20 mm outward, ensure the operation is set to Join, and click OK.


### 3. Create the Top-Right Circular Button

1. Click Create Sketch and select the top flat surface (100 mm × 30 mm) of the main body.
2. Select Create > Circle > Center Diameter Circle.
3. Position the center 15 mm from the right edge and 15 mm from the front/back edges (centered width-wise).
4. Set the circle diameter to 20 mm ($\varnothing 20$) and click Finish Sketch.
5. Select **Extrude (`E`)**, select the circle, set the height to **5 mm** upward, set Operation to **Join**, and click **OK**.


### 4. Create the Top-Left Square Button

1. Click Create Sketch on the same top flat surface of the main body (or reuse the previous sketch).
2. Select Create > Rectangle > Center Rectangle.
3. Place the center 15 mm from the left edge and 15 mm from the front/back edges.
4. Set the dimensions to 10 mm × 10 mm (derived from the surrounding 15 mm offsets across the 30 mm width: $30 - 15 - 5 - 5$ or standard 10 mm square) and click Finish Sketch.
5. Select Extrude (`E`), select the square profile, extrude upward by 5 mm (Join), and click OK.


### 5. Create the Center Trapezoidal Viewfinder / Prism

1. Click Create Sketch and select the top flat surface of the main body.
2. Draw a rectangle positioned 35 mm from the right edge (and 35 mm from the left edge, making it 30 mm long) spanning the full 30 mm depth of the block.
3. Click Finish Sketch.
4. Select Extrude (`E`), select this central rectangular profile, and extrude it upward by 10 mm (Join).
5. To create the 45° angled sides:
6. Select Modify > Chamfer.
7. Click both the left top edge and right top edge (the 30 mm edges running front-to-back) of the newly extruded center block.
8. Set the Chamfer Type to Distance and Angle, enter a distance of 10 mm and an angle of 45°, and click OK.



## INPUT
![image](https://user-images.githubusercontent.com/113594316/198495472-9a69edb1-f0c6-470c-b9ae-fe282fa6a678.png)


## SKETCH

<img width="826" height="748" alt="Screenshot 2026-12-03 211428" src="https://github.com/user-attachments/assets/12fbe46b-0c01-4be7-bbf5-6f62ce957a54" />
<img width="915" height="627" alt="Screenshot 2026-12-03 211355" src="https://github.com/user-attachments/assets/fcf4a3c1-bb49-4806-b98e-11898952562e" />
<img width="765" height="519" alt="Screenshot 2026-12-03 211314" src="https://github.com/user-attachments/assets/66065b1f-99b3-45fe-bfc2-7ed3cf1bd50a" />


## OUTPUT
<img width="1905" height="980" alt="Screenshot 2026-12-03 211240" src="https://github.com/user-attachments/assets/2b9a8c02-c225-4048-b6af-5e41269f5ed0" />
<img width="1908" height="877" alt="Screenshot 2026-12-04 085720" src="https://github.com/user-attachments/assets/4e970109-05cd-4d54-93cf-0e9fb9ceb1e9" />

## RESULT: 
 Thus, the 3D model is created from given isometric drawing.
