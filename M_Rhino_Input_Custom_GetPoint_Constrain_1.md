# GetPoint.Constrain Method (Brep, Int32, Int32, Boolean)
 

Constrains the picked point to lie on a brep.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Constrain(
	Brep brep,
	int wireDensity,
	int faceIndex,
	bool allowPickingPointOffObject
)
```

**VB**<br />
``` VB
Public Function Constrain ( 
	brep As Brep,
	wireDensity As Integer,
	faceIndex As Integer,
	allowPickingPointOffObject As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>brep</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />A brep to use as constraint.</dd><dt>wireDensity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />When wire_density<0, isocurve intersection snapping is turned off, when wire_density>=0, the value defines the isocurve density used for isocurve intersection snapping.</dd><dt>faceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />When face_index <0, constrain to whole brep. When face_index >=0, constrain to individual face.</dd><dt>allowPickingPointOffObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />defines whether the point pick is allowed to happen off object. When false, a "no no" cursor is shown when the cursor is not on the object. When true, a normal point picking cursor is used and the marker is visible also when the cursor is not on the object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if constraint could be applied.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="Overload_Rhino_Input_Custom_GetPoint_Constrain">Constrain Overload</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />