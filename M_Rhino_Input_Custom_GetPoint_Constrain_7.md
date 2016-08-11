# GetPoint.Constrain Method (Plane, Boolean)
 

constrain the picked point to lie on a plane.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Constrain(
	Plane plane,
	bool allowElevator
)
```

**VB**<br />
``` VB
Public Function Constrain ( 
	plane As Plane,
	allowElevator As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A plane to use as constraint.</dd><dt>allowElevator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if elevator mode should be allowed at user request.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if constraint could be applied.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="Overload_Rhino_Input_Custom_GetPoint_Constrain">Constrain Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />