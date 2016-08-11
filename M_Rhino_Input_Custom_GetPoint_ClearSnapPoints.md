# GetPoint.ClearSnapPoints Method 
 

Remove all snap points.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void ClearSnapPoints()
```

**VB**<br />
``` VB
Public Sub ClearSnapPoints
```


## Remarks
When point osnap is enabled, GetPoint will snap to points in the Rhino model. If you want the user to be able to snap to additional points, then use GetPoint::AddSnapPoints tp specify the locations of these additional points.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />