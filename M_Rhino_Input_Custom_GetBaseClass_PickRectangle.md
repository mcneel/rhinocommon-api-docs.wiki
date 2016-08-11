# GetBaseClass.PickRectangle Method 
 

If the get was a GetObjects() and the mouse was used to select the objects, then the returned rect has left < right and top < bottom. This rect is the Windows GDI screen coordinates of the picking rectangle. RhinoViewport.GetPickXform( pick_rect, pick_xform ) will calculate the picking transformation that was used. In all other cases, left=right=top=bottom=0;

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Rectangle PickRectangle()
```

**VB**<br />
``` VB
Public Function PickRectangle As Rectangle
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a><br />The picking rectangle; or 0 in the specified cases.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />