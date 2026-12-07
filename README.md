# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## STEP-2:  Select the Sketch Plane and measure diamention
 Select the TOP (XY) Plane
Base: 100 × 30 × 10 mm
Base holes: Ø12 mm, centres 70 mm apart
Vertical column: 20 × 20 mm, 45 mm high
Upper arm: 40 mm wide, 10 mm thick
Upper boss: Ø30 × 12 mm
Boss hole: Ø16 mm
Gusset thickness: 10 mm


## STEP-3: Create a Sketch 
Open Fusion and create a New Design.
Set the workspace to Design → Solid.
Create a new component using Create → New Component.
Set the document units to millimetres.
<img width="1082" height="603" alt="Screenshot 2026-12-02 115304" src="https://github.com/user-attachments/assets/19944a76-6908-450e-bff5-7fb49208c77b" />



## STEP-4: Extrude Sketch in XY Plane
Select the XY origin plane.
Click Create Sketch.
Choose Sketch → Create → Slot → Center to Center Slot.
Place the slot centre points at approximately (-35, 0) and (35, 0).
Set the slot width to 30 mm.
Finish the sketch.
Select the slot profile and choose Solid → Create → Extrude.
Extrude it 10 mm with operation New Body.
<img width="1006" height="555" alt="Screenshot 2026-12-02 115446" src="https://github.com/user-attachments/assets/a8d8c677-633a-4573-b273-e46f881f7515" />

## STEP-5:  Start the sketch command
   Select the top face of the base.
Create a new sketch.
Draw two circles, each Ø12 mm.
Place their centres on the horizontal centreline, 35 mm from the origin in opposite directions.
Finish the sketch.
Select both circles and extrude them using:- Operation: Cut
- Extent: Through All or All


## STEP-6: Select the Sketch Plane
1. Select the XZ origin plane.
2. Create a sketch.
3. Draw a rectangle:
   - Width: 20 mm
   - Bottom edge: at the top of the base, z = 10 mm
   - Top edge: z = 55 mm
4. Finish the sketch.
5. Extrude the rectangle 20 mm, using Symmetric direction.
6. Set the operation to Join.
If Fusion does not join the column to the base, extend the rectangle slightly below the base top, for example to z = 9.5 mm.
  
## STEP-7: Create a RECTANGLE 
1. Select the top face of the column.
2. Create a new sketch.
3. Draw a rectangle from approximately x = 0 to x = 55, with a width of 40 mm.
4. At the right end, draw a semicircular arc:
   - Arc centre: approximately x = 55
   - Radius: 20 mm
5. Trim away the straight right-side edge of the rectangle.
6. Finish the sketch.
7. Extrude the arm 10 mm upward with operation Join.
5. Create the upper cylindrical boss
1. Select the top face of the arm.
2. Create a sketch.
3. Draw a circle centred at the centre of the rounded arm end.
4. Set the circle diameter to 30 mm.
5. Finish the sketch.
6. Extrude it 12 mm using Join.
6. Cut the boss hole
1. Select the top face of the boss.
2. Create a sketch.
3. Draw a concentric circle with diameter 16 mm.
4. Finish the sketch.
5. Extrude the circle using:
   - Operation: Cut
   - Extent: Through All
You can also use Fusion’s Hole tool by selecting a sketch point or circular profile.
Autodesk Hole documentation
1.	Select Extrude.
2.	Select the Rectangle sketch.
3.	Click again to place the value.
4.	Type in the value of 32mm. 
5.	Press ENTER to accept the value.

## STEP-9: Create a TRIANGLE 
1.	Select Sketch > TRIANGLE > CENTER TRIANGLE .
2.	Now hover over the origin (center) of the sketch. You should see the cursor snap to this location.
3.	Click once to begin placing the TRIANGLE.
4.	Type the Tab button and enter the values 32mm and 12mm for the width and height respectively
5.	Click again to place the TRIANGLE.
6.	Click Finish Sketch after completing.

<img width="1157" height="597" alt="Screenshot 2026-12-02 115512" src="https://github.com/user-attachments/assets/da0cf490-252e-4d87-aaaa-3b65061e77a3" />


## STEP-10: 
7. Create the triangular gusset
1. Select Construct → Offset Plane.
2. Select the XZ origin plane.
3. Offset it toward the front side of the base by approximately 15 mm.
4. Create a sketch on this offset plane.
5. Draw a triangle with approximate points:
   - Bottom-left: (-25, 10)
   - Bottom-right: (0, 10)
   - Top-right: (0, 55)
6. Finish the sketch.
7. Extrude the triangle 10 mm toward the column.
8. Set the operation to Join.

## STEP-11:
Use Modify → Fillet.
Apply a small radius, such as 1–2 mm, to selected outer edges.
Apply an appearance using Modify → Appearance.
Save the design.

<img width="945" height="546" alt="Screenshot 2026-12-02 115814" src="https://github.com/user-attachments/assets/cd5300fe-3d59-4481-b233-356c94452bb1" />


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

Output:

<img width="1131" height="782" alt="Screenshot 2026-12-07 142407" src="https://github.com/user-attachments/assets/6e029b31-1b67-4f8c-92b9-500f8560daf2" />

<img width="1082" height="615" alt="Screenshot 2026-12-02 115112" src="https://github.com/user-attachments/assets/48631408-44b5-488b-aabf-2ae8a9b740e1" />


## RESULT: 
Thus, the 3D model is created from given isometric drawing.


