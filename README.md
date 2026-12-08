# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 04-11-2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Launch Autodesk Fusion 360 and start a new design from the File menu.
Confirm that the Design workspace and the Solid tab are active. Switch to
the Front view (XY Plane), then choose Create Sketch so the canvas turns
to face you.

<img width="327" height="321" alt="image" src="https://github.com/user-attachments/assets/4efcdc03-e06f-48ea-a0f0-48848b99dc04" />

2. Add a horizontal and a vertical construction line through the origin to act as
references. Use the Centre Point Arc tool to create an arc with a 110 mm
radius centred at the origin, sweeping across the upper half. Then close
the profile with a 220 mm horizontal line along the bottom, joining the two
ends of the arc, and confirm with Sketch Dimension that the radius and the
line length are fully defined.

<img width="341" height="280" alt="image" src="https://github.com/user-attachments/assets/e620a2dd-81f8-49c8-a64f-28b40b1c5974" />

3. In the same sketch, draw a 120 mm wide by 60 mm high rectangle at the
centre, with its bottom edge aligned to the horizontal line. Dimension the
rectangle with Sketch Dimension, and check that it is centred about the
vertical construction line. Then click Finish Sketch.

4. Choose Extrude and select the outer arc profile, excluding the rectangle so
that it stays open. Set the distance to 150 mm and the direction to
Symmetric so that the body extends evenly on both sides of the sketch
plane, then click OK to confirm.

5. Choose Extrude again and set the operation to Cut. Select the central 120
mm × 60 mm rectangle, set the extent to Through All, and confirm the cut
through the 150 mm thick body to form the opening of the arch.

<img width="358" height="393" alt="image" src="https://github.com/user-attachments/assets/3dcf21a0-7065-44a5-ae3f-1310510fac26" />

6. Switch to the Top view (XZ Plane) and start a new sketch. Draw a
horizontal centreline through the origin to serve as the reference for the
base tabs.

7. Mark points 150 mm to the left and right of the centre on the centreline,
which gives a 300 mm centre distance. At each point, draw a Ø40 mm
circle and a concentric circle with a 60 mm radius, and apply the
dimensions with Sketch Dimension.

8. Connect the outer circles with lines along their top and bottom edges,
adding Tangent constraints at the joints, to form a slot-shaped outline. Trim
the extra segments, hovering over each one to preview the result before
clicking, and then click Finish Sketch

<img width="460" height="325" alt="image" src="https://github.com/user-attachments/assets/f11f098d-64c3-41fb-be96-06b9695a9404" />

<img width="461" height="292" alt="image" src="https://github.com/user-attachments/assets/ee768086-9fc7-411c-99d1-5a16fc967c02" />

9. Choose Extrude and select the slot-shaped region, leaving the Ø40 mm
holes open. Set the distance to 30 mm, choose the Join operation so the
tabs merge with the arch into a single body, and click OK to create the
base tabs.

10. Start a new sketch on the arch's top face or on the Top view (XZ Plane).
Draw a centred Ø20 mm circle with the Center Diameter Circle tool and
add its dimension. Then click Finish Sketch.

11.Use Extrude with the Cut operation to create the Ø20 mm hole through the
top of the arch. Set the extent to Through All (or to a distance greater than
the wall thickness) so that the hole passes completely through.

12. Verify the dimensions against the orthographic drawing:
  300 mm centre distance
    
  420 mm overall length
  
  Ø40 mm and Ø20 mm holes
  
  R60 and R110
  
  a 120 mm × 60 mm opening
  
  30 mm base thickness
  
  150 mm width
  
  110 mm height.
  
  then save the model with the required file name.

13. Open the Drawing workspace and create an ISO-standard drawing.
Include the Front, Top, Right, and Isometric views, add the required
dimensions, and review each view for correct alignment and completeness.
Finally, save the drawing.

## INPUT:

<img width="621" height="347" alt="image" src="https://github.com/user-attachments/assets/21bbf58c-c738-4c58-a755-0615ed7c313b" />


## OUTPUT:

<img width="561" height="417" alt="image" src="https://github.com/user-attachments/assets/72cabf1f-ee35-44a3-a778-619f83bd703e" />


<img width="507" height="362" alt="image" src="https://github.com/user-attachments/assets/c6b7296c-02be-452a-b6bf-c6732221c8e6" />


## RESULT:
Thus, 3D model is created from orthographic projection.



